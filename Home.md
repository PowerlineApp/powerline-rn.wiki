Welcome to the powerline-rn wiki!

# Troubleshooting

## Android

* While resolving module `react-native-vector-icons/Ionicons`, the Haste package `react-native-vector-icons` was found. However the module `Ionicons` could not be found within the package. Indeed, none of these files exist:

Solution: rm ./node_modules/react-native/local-cli/core/__fixtures__/files/package.json


## iOS

* Deal with The name `react-native` was looked up in the Haste module map. It cannot be resolved ios build (ci jenkins) in React native

Solution: https://medium.com/@nhancv/deal-with-duplicate-error-package-ios-build-ci-jenkins-in-react-native-cc5dd7b96e8