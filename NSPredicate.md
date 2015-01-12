# Contents

* Enum
  - [NSLogicOperator](#nslogicoperator)
  - [NSPredicateOperator](#nspredicateoperator)
* Init
  - [init(firstPredicate, secondPredicate, predicateOperator)](#init)
* Class methods
  - [predicateBuilder](#predicatebuilder)

## NSLogicOperator

```swift
public enum NSLogicOperator : String {
    case And = "AND"
    case Or = "OR"
}
```
## NSPredicateOperator

```swift
public enum NSPredicateOperator : String {
    case And = "AND"
    case Or = "OR"
    case In = "IN"
    case Equal = "=="
    case NotEqual = "!="
    case GreaterThan = ">"
    case GreaterThanOrEqual = ">="
    case LessThan = "<"
    case LessThanOrEqual = "<="
}
```
## Init
```swift
init firstPredicate : NSPredicate, secondPredicate: NSPredicate, predicateOperator: NSLogicOperator )
```
Combine two predicates using the desired NSLogicOperator (AND, OR)

Example 
```swift
let firstLevelPredicate = NSPredicate(format: "level > 1")!
let secondLevelPredicate = NSPredicate (format: "level =< 36")!
let typePredicate = NSPredicate(format: "type.id = 1")!
let namePredicate = NSPredicate (format: "name == Charmender")!
    
var  expectedPredicate = NSPredicate(firstPredicate: firstLevelPredicate, secondPredicate: secondLevelPredicate, predicateOperator: .Or) // is the same of NSPredicate(format: "(level > 1) OR (level =< 36)")
expectedPredicate = NSPredicate(firstPredicate: firstLevelPredicate, secondPredicate: secondLevelPredicate & namePredicate, predicateOperator: .Or) // is the same ofNSPredicate(format: "(level > 1) OR (level =< 36 AND name == Charmender)")
```
## PredicateBuilder

```swift
public class func predicateBuilder(attribute: String!, value: AnyObject, predicateOperator: NSPredicateOperator) -> NSPredicate? 
```


 