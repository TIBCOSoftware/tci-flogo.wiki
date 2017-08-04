## Send a message
To send a message to Amazon SQS we'll create a Send Message activity.
 The API that we follow is documented by [Amazon](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_SendMessage.html).

### activity.json
```
{
    "name": "sqssendmessage",
    "version": "1.0.0",
    "author": "TIBCO Software Inc.",
    "type": "flogo:activity",
    "title": "Send SQS Message",
     
    "display": {
       "category": "AWS",
       "visible": true,
       "smallIcon": "sqssendmessage-small-icon.png",
       "largeIcon": "sqssendmessage-large-icon.png",
       "description": "This activity sends a message to the queue"
    },
 
    "ref": "github.com/TIBCOSoftware/tci/examples/AWS/activity/sqssendmessage",
    "inputs": [
           {
            //Select SQS connection from the list
            "name": "sqsConnection",
            "type": "object",
            "required": true,
            "display":{
              "name": "SQS Connection",
              "description": "Select SQS Connection",
              "type": "connection"
            },
            "allowed":[]
           },
           {
            //Select Queue URL from the list
            "name": "queueUrl",
            "type": "string",
            "required": true,
            "display":{
              "name": "Queue URL",
              "description": "Select Queue URL"
            },
            "allowed":[]
           },
           {
            //Set message attributes
            //JSON should be in the below format
            //{
  		// "<Attrubute1Name>": {
    		//	DataType: "",
    		//	StringValue: ""
   		// },
  		// "<Attrubute2Name>": {
    		//	DataType: "",
    		//	StringValue: ""
   		// },
  		//	...
 	    //}
            "name": "MessageAttribute",
            "type": "complex_type",
            "required": false,
            "display": {
               "name": "Message Attributes",
               "description": "Set message attributes",
               "type": "texteditor",
               "syntax": "json",
               "mappable": true
            },
            //Sample attributes that users can update
            "value": {
              "metadata": "",
              "value": "{ \"Attr1\": {DataType: \"String\",StringValue: \"value1\"},\"Attr2\": {DataType: \"String\",StringValue: \"value2\"}}"
           },
           {
            "name": "DelaySeconds",
            "type": "number",
            "required": false
           },
           {
            "name": "MessageBody",
            "type": "string",
            "required": true
           }
    ],
  
    "outputs": [
           {
            "name": "MessageId",
            "type": "string"
          }
    ]
}
```

### activity.module.ts
```typescript
import { HttpModule } from "@angular/http";
import { NgModule } from "@angular/core";
import { CommonModule } from "@angular/common";
import { SQSSendMessageActivityContributionHandler} from "./activity";
import { WiServiceContribution} from "wi-studio/app/contrib/wi-contrib";


@NgModule({
  imports: [
  	CommonModule,
  	HttpModule,
  ],
  providers: [
    {
       provide: WiServiceContribution,
       useClass: SQSSendMessageActivityContributionHandler
     }
  ]
})

export default class ConcatActivityModule {

}
```

### activity.ts
The TypeScript code to fetch the SQS connection and Queue URLs.
```typescript
import {Observable} from "rxjs/Observable";
import {Injectable, Injector, Inject} from "@angular/core";
import {Http, Response, Headers} from "@angular/http";
import {
    WiContrib,
    WiServiceHandlerContribution,
    IValidationResult,
    ValidationResult,
    IFieldDefinition
    IActivityContribution,
    IConnectorContribution
    ActionResult,
    IActionResult,
    ConnectorUtils,
    CORSUtils
} from "wi-studio/app/contrib/wi-contrib";
import {AWS} from 'aws-sdk';

@WiContrib({})
@Injectable()
export class SQSSendMessageActivityContributionHandler extends WiServiceHandlerContribution {
    constructor( @Inject(Injector) injector) {
        super(injector);
    }

    value = (fieldName: string, context: IActivityContribution): Observable<any> | any => {
        if(fieldName === "sqsConnection") {
           //Connector ID must match with the name defined in connector.json
           return ConnectorUtils.getConnectionNames("tibco-sqs");
        } else if(fieldName === "queueUrl") {
           let connectionField: IFieldDefinition = context.getField("sqsConnection");
           // Read connection name 
           if(connectionField.value) {
            //Read connection configuration
            let connectionConfig: IConnectionContribution = ConnectorUtils.getConnectionConfiguration(connectionField.value);
            if(connectionConfig) {
               	let accessKeyId: IFieldDefinition = connectionConfig.getField("accessKeyId");
         		let secreteKey: IFieldDefinition = connectionConfig.getField("secreteAccessKey");
         		let region: IFieldDefinition = connectionConfig.getField("region");
         		AWS.config.update({
               		region: region.value,
               		credentials: new AWS.Credentials(accessKeyId.value, secreteKey.value)
         		});
         		let sqs = new AWS.SQS();
         		let params = {};
		 		sqs.listQueues(params, function(err, data) {
  		 	   		if (err) {
    		   			return string[];
  		    		} else {
    		  			return data.QueueUrls;
  		    		}
		 		});
            }
           }
        } 
        return null;
    }
 
    validate = (fieldName: string, context: IActivityContribution): Observable<IValidationResult> | IValidationResult => {
       if(fieldName === "sqsConnection") {
         let connection: IFieldDefinition = context.getField("sqsConnection");
         if (connection.value === null) {
              return ValidationResult.newValidationResult().setError("AWS-SQS-SENDMSG-4000","SQS Connection must be configured");
         }
       } else if(fieldName === "queueUrl") {
         let queueUrl: IFieldDefinition = context.getField("queueUrl"); 
         if (queueUrl.value === null) {
              return ValidationResult.newValidationResult().setError("AWS-SQS-SENDMSG-4001","Queue URL must be configured");
         }
       }
      return null; 
    }
}
```

### activity.go
The runtime code
```go
package sqssendmessage

import (
    "github.com/TIBCOSoftware/flogo-lib/core/activity"
    "github.com/TIBCOSoftware/flogo-lib/logger"
    "github.com/aws/aws-sdk-go/aws"
    "github.com/aws/aws-sdk-go/aws/credentials"
    "github.com/aws/aws-sdk-go/aws/session"
    "github.com/aws/aws-sdk-go/service/sqs"
    "github.com/TIBCOSoftware/flogo-lib/core/data"
)

const (
    ivConnection         = "sqsConnection"
    ivQueueUrl           = "queueUrl"
    ivMessageAttributes  = "MessageAttributes"
    ivDelaySeconds       = "DelaySeconds"
    ivMessageBody        = "MessageBody"
    ovMessageId          = "MessageId"
)

var activityLog = logger.GetLogger("aws-activity-sqssendmessage")

type SQSSendMessageActivity struct {
	metadata *activity.Metadata
}

func NewActivity(metadata *activity.Metadata) activity.Activity {
	return &SQSSendMessageActivity{metadata: metadata}
}

func (a *SQSSendMessageActivity) Metadata() *activity.Metadata {
	return a.metadata
}
func (a *SQSSendMessageActivity) Eval(context activity.Context) (done bool, err error) {
    activityLog.Info("Executing SQS Send Message activity")
    //Read Inputs
    if context.GetInput(ivConnection) == nil {
      return false, activity.NewError("SQS connection is not configured", "SQS-SENDMESSAGE-4001", nil)
    }
    
    if context.GetInput(ivQueueUrl) == nil {
      return false, activity.NewError("SQS Queue URL is not configured", "SQS-SENDMESSAGE-4002", nil)
    }
    
    if context.GetInput(ivMessageBody) == nil {
      return false, activity.NewError("Message body is not configured", "SQS-SENDMESSAGE-4003", nil)
    }


    //Read connection details
    connectionInfo := context.GetInput(ivConnection).(map[string]interface{})
    session, err := session.NewSession(aws.NewConfig().WithRegion(connectionInfo["region"].(string)).WithCredentials(credentials.NewStaticCredentials(connectionInfo["accessKeyId"].(string), connectionInfo["secreteAccessKey"].(string), "")))
    if err != nil {
      return false, activity.NewError(fmt.Sprintf("Failed to connect to AWS due to error:%s. Check credentials configured in the connection:%s.",err.Error(),connectionInfo["name"].(string)), "SQS-SENDMESSAGE-4004", nil)
    }
    //Create SQS service instance
    sqsSvc := sqs.New(session)
    sendMessageInput := &sqs.SendMessageInput{}
    sendMessageInput.QueueUrl = aws.String(context.GetInput(ivQueueUrl).(string))
    sendMessageInput.MessageBody = aws.String(context.GetInput(ivMessageBody).(string))
    
    messageAttributes := context.GetInput(ivMessageAttributes).(*data.ComplexObject)
    if context.GetInput(ivMessageAttributes) != nil {
      //Add message attributes
      messageAttributes := context.GetInput(ivMessageAttributes).(*data.ComplexObject)
      attrs := make(map[string]*sqs.MessageAttributeValue, len(messageAttributes.Value))
      for k, v := range messageAttributes.Value { 
        attrs[k] = &sqs.MessageAttributeValue{
          DataType: aws.String(v["DataType"].(string)),
          StringValue:  aws.String(v["StringValue"].(string)),
        }
      }
      sendMessageInput.MessageAttributes = attrs
    }

    delaySeconds := context.GetInput(ivDelaySeconds)
    if delaySeconds != nil {
      sendMessageInput.DelaySeconds = aws.Int64(delaySeconds.(int64))
    }

    //Send message to SQS
    response, err1 := sqsSvc.SendMessage(sendMessageInput)
    if err1 != nil {
       return false, activity.NewError(fmt.Sprintf("Failed to send message to SQS due to error:%s",err1.Error()), "SQS-SENDMESSAGE-4005", nil)
    }

    //Set Message ID in the output
    context.SetOutput(ovMessageId,*response.MessageId)    
	return true, nil
}
```

### activity_test.go
The unit tests 😄 
```go
package sqssendmessage

import (
	"testing"
	"github.com/TIBCOSoftware/flogo-contrib/action/flow/test"
	"github.com/TIBCOSoftware/flogo-lib/core/activity"
        "github.com/stretchr/testify/assert"
	"io/ioutil"
        "github.com/TIBCOSoftware/flogo-lib/core/data" 
)

var activityMetadata *activity.Metadata
var connectionData = ``
func getActivityMetadata() *activity.Metadata {
	if activityMetadata == nil {
		jsonMetadataBytes, err := ioutil.ReadFile("activity.json")
		if err != nil {
			panic("No Json Metadata found for activity.json path")
		}
		activityMetadata = activity.NewMetadata(string(jsonMetadataBytes))
	}
	return activityMetadata
}

func TestActivityRegistration(t *testing.T) {
	act := NewActivity(getActivityMetadata())
	if act == nil {
		t.Error("Activity Not Registered")
		t.Fail()
		return
	}
}

func TestEval(t *testing.T) {
	act := NewActivity(getActivityMetadata())
	tc := test.NewTestActivityContext(act.Metadata())


    dummyConnectionData := make(map[string]string, 4)
    //Use your AWS information
    dummyConnectionData["name"] = "My SQS Connection"
    dummyConnectionData["accesskeyId"] = "<YOUR ACCESS KEY ID>"
    dummyConnectionData["secreteAccessKey"] = "<YOUR SECRETE ACCESS KEY>"
    dummyConnectionData["region"] = "<REGION NAME WHERE SQS IS RUNNING>"


	tc.SetInput(ivConnection, dummyConnectionData)
    tc.SetInput(ivQueueUrl, <YOUR SQS QUEUE URL>)
    tc.SetInput(ivMessageBody, "Message from TIBCO")


	done, err := act.Eval(tc)
    assert.Nil(t, err)
}
```