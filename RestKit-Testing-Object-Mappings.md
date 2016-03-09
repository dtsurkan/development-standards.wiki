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

```Objective-c
//
//  DriverRateTests.m
//  CarOnFly
//
//  Created by Dmitriy Tsurkan on 3/9/16.
//  Copyright © 2016 Bizicosoft Dev. All rights reserved.
//

#import <XCTest/XCTest.h>
#import "DriverRate.h"

#import <RestKit/RestKit.h>
#import <RestKit/Testing.h>

@interface DriverRateTests : XCTestCase

@end

@implementation DriverRateTests

- (void)setUp {
    [super setUp];
    
    // Configure RKTestFixture
    NSBundle *testTargetBundle = [NSBundle bundleWithIdentifier:@"com.onflydevelopment.CarOnFlyTests"];
    [RKTestFixture setFixtureBundle:testTargetBundle];
}

- (void)tearDown {
    [super tearDown];
}


#pragma mark - Tests
- (void)testMappingOfRateId {
    DriverRate *driverRate = [DriverRate new];
    RKMappingTest *test = [self driverRateMappingTestForObject:driverRate];
    
    [test addExpectation:[RKPropertyMappingTestExpectation expectationWithSourceKeyPath:@"id"
                                                                     destinationKeyPath:@"rateID"
                                                                        evaluationBlock:^BOOL(RKPropertyMappingTestExpectation *expectation,
                                                                                              RKPropertyMapping *mapping,
                                                                                              id mappedValue, NSError *__autoreleasing *error) {
                                                                            return YES;
                                                                        }]];
    
    XCTAssertTrue([test evaluate], @"The orderID has not been set up!");
}

- (void)testMappingOfValue {
    DriverRate *driverRate = [DriverRate new];
    RKMappingTest *test = [self driverRateMappingTestForObject:driverRate];
    
    [test addExpectation:[RKPropertyMappingTestExpectation expectationWithSourceKeyPath:@"value"
                                                                     destinationKeyPath:@"value"
                                                                        evaluationBlock:^BOOL(RKPropertyMappingTestExpectation *expectation,
                                                                                              RKPropertyMapping *mapping,
                                                                                              id mappedValue, NSError *__autoreleasing *error) {
                                                                            return YES;
                                                                        }]];
    
    XCTAssertTrue([test evaluate], @"The value has not been set up!");
}

- (void)testMappingOfRateType {
    DriverRate *driverRate = [DriverRate new];
    RKMappingTest *test = [self driverRateMappingTestForObject:driverRate];
    
    [test addExpectation:[RKPropertyMappingTestExpectation expectationWithSourceKeyPath:@"rateType"
                                                                     destinationKeyPath:@"rateType"
                                                                        evaluationBlock:^BOOL(RKPropertyMappingTestExpectation *expectation,
                                                                                              RKPropertyMapping *mapping,
                                                                                              id mappedValue, NSError *__autoreleasing *error) {
                                                                            return YES;
                                                                        }]];
    
    XCTAssertTrue([test evaluate], @"The rateType has not been set up!");
}

- (void)testMappingOfCurrency {
    DriverRate *driverRate = [DriverRate new];
    RKMappingTest *test = [self driverRateMappingTestForObject:driverRate];
    
    [test addExpectation:[RKPropertyMappingTestExpectation expectationWithSourceKeyPath:@"currency"
                                                                     destinationKeyPath:@"currency"
                                                                        evaluationBlock:^BOOL(RKPropertyMappingTestExpectation *expectation,
                                                                                              RKPropertyMapping *mapping,
                                                                                              id mappedValue, NSError *__autoreleasing *error) {
                                                                            return YES;
                                                                        }]];
    
    XCTAssertTrue([test evaluate], @"The currency has not been set up!");
}

- (void)testMappingOfInUse {
    DriverRate *driverRate = [DriverRate new];
    RKMappingTest *test = [self driverRateMappingTestForObject:driverRate];
    
    [test addExpectation:[RKPropertyMappingTestExpectation expectationWithSourceKeyPath:@"inUse"
                                                                     destinationKeyPath:@"inUse"
                                                                        evaluationBlock:^BOOL(RKPropertyMappingTestExpectation *expectation,
                                                                                              RKPropertyMapping *mapping,
                                                                                              id mappedValue, NSError *__autoreleasing *error) {
                                                                            return YES;
                                                                        }]];
    
    XCTAssertTrue([test evaluate], @"The inUse has not been set up!");
}

- (void)testOfFullValue {
    DriverRate *driverRate = [DriverRate new];
    RKMappingTest *test = [self driverRateMappingTestForObject:driverRate];
    
    [test addExpectation:[RKPropertyMappingTestExpectation expectationWithSourceKeyPath:@"id"
                                                                     destinationKeyPath:@"rateID"
                                                                        evaluationBlock:^BOOL(RKPropertyMappingTestExpectation *expectation,
                                                                                              RKPropertyMapping *mapping,
                                                                                              id mappedValue, NSError *__autoreleasing *error) {
                                                                            return YES;
                                                                        }]];
    
    XCTAssertTrue([test evaluate], @"The rateID has not been set up!");
    XCTAssertNotNil([driverRate fullValue], @"The currency code has not been set up!");
}

- (void)testOfValueForRate {
    DriverRate *driverRate = [DriverRate new];
    RKMappingTest *test = [self driverRateMappingTestForObject:driverRate];
    
    [test addExpectation:[RKPropertyMappingTestExpectation expectationWithSourceKeyPath:@"id"
                                                                     destinationKeyPath:@"rateID"
                                                                        evaluationBlock:^BOOL(RKPropertyMappingTestExpectation *expectation,
                                                                                              RKPropertyMapping *mapping,
                                                                                              id mappedValue, NSError *__autoreleasing *error) {
                                                                            return YES;
                                                                        }]];
    
    XCTAssertTrue([test evaluate], @"The rateID has not been set up!");
    XCTAssertNotNil([driverRate valueForRate], @"The rateType has not been set up!");
}

#pragma mark - Helper
- (RKObjectMapping *)driverRateMapping {
    RKObjectMapping *mapping = [RKObjectMapping mappingForClass:[DriverRate class]];
    [mapping addAttributeMappingsFromDictionary:@{
                                                  @"id": @"rateID",
                                                }];
    [mapping addAttributeMappingsFromArray:@[@"value", @"rateType", @"currency", @"inUse"]];
    return mapping;
}

- (RKMappingTest *)driverRateMappingTestForObject:(id)destinationObject {
    id parsedJSON = [RKTestFixture parsedObjectWithContentsOfFixture:@"DriverRate.json"];
    RKMappingTest *driverRateMapping = [RKMappingTest testForMapping:[self driverRateMapping] sourceObject:parsedJSON destinationObject:destinationObject];
    return driverRateMapping;
}

@end
``` 