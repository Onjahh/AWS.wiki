{
  "Type" : "AWS::ApiGateway::ApiKey",
  "Properties" : {
      "CustomerId" : String,
      "Description" : String,
      "Enabled" : Boolean,
      "GenerateDistinctId" : Boolean,
      "Name" : String,
      "StageKeys" : [ StageKey, ... ],
      "Tags" : [ Tag, ... ],
      "Value" : String
    }
}
