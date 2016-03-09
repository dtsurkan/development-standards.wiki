Now that we can easily access test data via the RKTestFixture interface, we can begin unit testing our object mappings. To do so, we'll work with the RKMappingTest (API Docs) and RKPropertyMappingTestExpectation (API Docs) classes. RKMappingTest provides an interface for setting expectations about how an object mapping operation should transform data at a source keyPath into a new representation on a destination keyPath.

Let's take a look at an example:

```Objective-c
@interface DriverRate : RestModel

@property (nonatomic, strong) NSNumber *rateID;
@property (nonatomic, strong) NSNumber *value;
@property (nonatomic, strong) NSString *rateType;
@property (nonatomic, strong) NSDictionary *currency;
@property (nonatomic, strong) NSNumber *inUse;
@property (nonatomic, strong) NSNumber *cityId;

- (NSString *)fullValue;
- (NSAttributedString *)valueForRate;

@end
``` 