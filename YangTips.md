## Choice
```yang
  list keyValuePairs {
    key "name";

    leaf name {
      type string;
    }
    
    choice value {
     case str {
       leaf strValue {
         type string;
       }
     }
     case num {
       leaf numValue {
         type int64;
       }
     }
     case bool {
       leaf boolValue {
         type boolean;
       }
     }
     case strList {
       leaf-list strListValue {
         type string;
       }
     }
     case numList {
       leaf-list numListValue {
         type int64;
       }
     }
     case boolList {
       leaf-list boolListValue {
         type boolean;
       }
     }
    }
  }
```