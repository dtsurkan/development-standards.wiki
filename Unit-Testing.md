
* [Testing Singletons](https://github.com/dtsurkan/DTProjectExample/wiki/The-Art-of-Code)


### Testing Singletons

MySingleton.h
```Objective-c
//
//  MySingleton.h
//
//  This class provides basic Singleton functionality.
//  It is intended for use as a parent class for singletons.

#import <Foundation/Foundation.h>

@interface MySingleton : NSObject

+ (instancetype)sharedInstance;

@end
``` 
MySingleton.m
```Objective-c
//
//  MySingleton.m
//
//  This class provides basic Singleton functionality.
//  It is intended for use as a parent class for singletons.
//

#import "MySingleton.h"

@implementation MySingleton

+ (instancetype)sharedInstance {
    static dispatch_once_t onceToken = 0;
    
    __strong static id _sharedObject = nil;
    dispatch_once(&onceToken, ^{
        _sharedObject = [[self alloc] init];
    });
    return _sharedObject;
}

@end
``` 

SingletonTests
```Objective-c
//
//  SingletonTests.m
//

#import <XCTest/XCTest.h>
#import "MySingleton.h"

@interface SingletonTests : XCTestCase
@end

@implementation SingletonTests

#pragma mark - helper methods

- (MySingleton *)createUniqueInstance {
    return [[SingletonByChoice alloc] init];
}

- (MySingleton *)getSharedInstance {
    return [MySingleton sharedInstance];
}

#pragma mark - tests

- (void)testSingletonSharedInstanceCreated {
    XCTAssertNotNil([self getSharedInstance]);
}

- (void)testSingletonUniqueInstanceCreated {
    XCTAssertNotNil([self createUniqueInstance]);
}

- (void)testSingletonReturnsSameSharedInstanceTwice {
    MySingleton *s1 = [self getSharedInstance];
    XCTAssertEqual(s1, [self getSharedInstance]);
}

- (void)testSingletonSharedInstanceSeparateFromUniqueInstance {
    MySingleton *s1 = [self getSharedInstance];
    XCTAssertNotEqual(s1, [self createUniqueInstance]);
}

- (void)testSingletonReturnsSeparateUniqueInstances {
    MySingleton *s1 = [self createUniqueInstance];
    XCTAssertNotEqual(s1, [self createUniqueInstance]);
}

@end
``` 