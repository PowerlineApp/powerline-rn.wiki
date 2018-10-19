Welcome to the powerline-rn wiki!

# Troubleshooting

## Android

* While resolving module `react-native-vector-icons/Ionicons`, the Haste package `react-native-vector-icons` was found. However, the module `Ionicons` could not be found within the package. Indeed, none of these files exist:

Solution: `rm ./node_modules/react-native/local-cli/core/ __fixtures__/files/package.json`
* https://github.com/facebook/react-native/issues/16263#issuecomment-342401913

To fix the long file name issue, I made some tweaks.https://github.com/PowerlineApp/powerline-rn/wiki/_new

`function getAndroidResourceIdentifier(asset: PackagerAsset) {`
  `var folderPath = getBasePath(asset);`
  `return (folderPath + '/' + asset.name)`
    `.toLowerCase()`
    `.replace(/\//g, '_')           // Encode folder structure in file name`
    `.replace(/([^a-z0-9_])/g, '')  // Remove illegal chars`
    `.replace(/^assets_/, '')`
    `.substr(100);      // Remove "assets_" prefix`
`}`
* uncompiled PNG file passed as argument. Must be compiled first into .flat file.. error: failed parsing overlays.

Add android.enableAapt2=false on gradle.properties

* error: Duplicate file. Original is here.

https://github.com/facebook/react-native/issues/5787#issuecomment-383407482

## iOS

* Deal with The name `react-native` was looked up in the Haste module map. It cannot be resolved ios build (ci jenkins) in React native

Solution: https://medium.com/@nhancv/deal-with-duplicate-error-package-ios-build-ci-jenkins-in-react-native-cc5dd7b96e8