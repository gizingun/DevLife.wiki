### Bridging and umbrella headers

Bridging and umbrella do the same thing, in essence
- They notify their consumers which portions are exposed to their use, in the header's context

#### Umbrella header

The ` master` header(file) for a framework
- In the context of a framework, it tells its consumers which framework portions are publicly available without the headers needing to be manually imported one by one

#### Briding header

A bridging header belongs to the scope of an app instead of a framework
- it bridges `Objective-C` files to `Swift`

#### Exposing `Objective-C` to `Swift`

Make bridging header and configuration it in project settings
- `Swift Compiler - General` > `Objective-C Bridging Header`

#### Exposing `Swift` to `Objective-C`

Just use annotation `@objc`
- Swift automatically synthesized this Objective-C property to mirror the Swift counterpart you've annoted `@obc`
- `@obj` annotation is only appied to an extension of a class 
- `@objc(`Function Name`)` : full name exposed to Objective-C code 
- `@objcMember` : automatically exposed to Objective-C (all of its members)