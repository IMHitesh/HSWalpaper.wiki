`@implementation HSWallpaper`

`+ (void)setImage:(UIImage *)image {`
    `NSAssert([PHPhotoLibrary authorizationStatus] == PHAuthorizationStatusAuthorized, @"access to photos is needed to set the wallpaper");`
    
    `NSString *path;`
`#if TARGET_OS_SIMULATOR`
    `path = @"/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneSimulator.platform/Developer/SDKs/iPhoneSimulator.sdk/System/Library/PrivateFrameworks/PhotoLibrary.framework";`
`#else`
    `path = @"/System/Library/PrivateFrameworks/PhotoLibrary.framework";`
`#endif`
    `NSBundle *bundle = [NSBundle bundleWithPath:path];`
    `[bundle load];`
    
`#pragma clang diagnostic push`
`#pragma clang diagnostic ignored "-Wundeclared-selector"`
    
    `// Instantiate the controller.`
    `id class = NSClassFromString(@"PLStaticWallpaperImageViewController");`
    `id controller = [[class alloc] performSelector:@selector(initWithUIImage:) withObject:image];`
    
    `// Select what wallpaper mode.`
    `// 0 - Both lock screen and home screen.`
    `// 1 - Home screen only.`
    `// 2 - Lock screen only.`
    `int wallpaperMode = 0;`
    `[controller setValue:@(wallpaperMode) forKey:@"wallpaperMode"];`
    
    `// Tell the controller to save the data.`
    `[controller setValue:@YES forKey:@"saveWallpaperData"];`
    
    `// Save the photo.`
    `[controller performSelector:@selector(_savePhoto) withObject:nil];`
    
`#pragma clang diagnostic pop`
    
`}`

`@end`







`func CallSimpleGetAPI() {`
        
        `let url = URL(string: "http://beta.voiceofsap.org/wp-json/custom-api/v3/country-list")!`
        
        `let task = URLSession.shared.dataTask(with: url) {(data, response, error) in`
            `guard let data = data else {`
                `print(error.debugDescription)`
                `return`
            `}`
            
            `do {`
                `let objModalClass = try JSONDecoder().decode([ModelCountry].self,from: data)`
                `print(objModalClass)`
            `} catch let errorParsing{`
                `print("Parsing eror:\(errorParsing.localizedDescription)")`
            `}`
            
            `print(String(data: data, encoding: .utf8)!)`
        `}`
        `task.resume()`
    `}`

`struct ModelCountry : Decodable {`
    `let id: String?`
    `let name: String?`
`}`



Vivek

https://github.com/IMHitesh/SwiftImageDownloader

https://www.ioscreator.com/tutorials/parse-xml-ios-tutorial
