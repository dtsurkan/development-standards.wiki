### Testing Singletons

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


