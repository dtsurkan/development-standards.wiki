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
