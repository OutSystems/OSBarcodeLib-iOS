# OSBarcodeLib

The `OSBarcodePluginLib-iOS` is a library built using `Swift` that offers you a barcode scanner for your iOS application. Supports many popular encoding types of 1D and 2D barcodes, such as:
- 1D Barcodes
	- Codabar
	- Code 39
	- Code 93
	- Code 128
	- Databar (GS1)
	- EAN-8
	- EAN-13
	- ITF
	- ITF-14
	- ISBN-10
	- ISBN-13
	- ISBN-13 Dual Barcode
	- RSSExpanded
	- UPC-A
	- UPC-E
- 2D Barcodes
	- Aztec Code
	- Data Matrix
	- Micro PDF 417
	- Micro QR
	- PDF 417
	- QR Code

The `OSBARCManagerProtocol` protocol provides the main feature of the library, which is the **Barcode Scanner**, to be detailed in the following sections. 
The `OSBARCManagerFactory` provides a way to create the Scanner Flow Manager - the `OSBARCManager` that implements the `OSBARCManagerProtocol` protocol.

## Index

- [Motivation](#motivation)
- [Usage](#usage)
- [Methods](#methods)
    - [Scan Barcode](#scan-barcode)

## Motivation

This library is to be used by the [Barcode Plugin](https://github.com/OutSystems/cordova-outsystems-barcode). The repository contains a `scripts/build_framework.sh` script that allows the creation of the `OSBarcodeLib.xcframework`. This framework should then be imported into the Cordova bridge as a framework.

## Usage

> Replace `${version to use}` below with the version you want to use. Check the [Releases page](https://github.com/OutSystems/OSBarcodeLib-iOS/releases) for available versions.

The library is distributed as a Swift Package, using the release tag as the version. Add the following to your `Package.swift` file:

```swift
dependencies: [
    .package(url: "https://github.com/OutSystems/OSBarcodeLib-iOS.git", from: "${version to use}")
]
```

> **CocoaPods:** versions up to 3.0.1 are available on CocoaPods as `OSBarcodeLib`. Later versions are not published there, because the CocoaPods trunk is read-only. Use Swift Package Manager to get them. For example, the `vibrateOnScan` option, added in 3.1.0, is not available through CocoaPods.

The following is an example of how to insert version 3.0.1 into a Cordova plugin that uses CocoaPods (through the `plugin.xml` file). Use `nospm="true"` so that the pod is only used by projects that don't use Swift Package Manager.

```xml
<podspec>
    <config>
        <source url="https://cdn.cocoapods.org/"/>
    </config>
    <pods use-frameworks="true">
        ...
        <pod name="OSBarcodeLib" spec="3.0.1" nospm="true" />
        ...
    </pods>
</podspec>
```

It can also be included as a dependency (version 3.0.1 or earlier) on other podspecs.

```ruby
Pod::Spec.new do |s|
  ...
  s.dependency 'OSBarcodeLib', '3.0.1'
  ...
end
```

## Methods

The library uses the following method to interact with:

### Scan Barcode

```swift
func scanBarcode(with parameters: OSBARCScanParameters) async throws -> OSBARCScanResult
```

Triggers the barcode scanner, returning asynchronously, if successful, the scanned value. In case of error, it can throw one of the following:
- **cameraAccessDenied**: if camera access has not been given.
- **scanningCancelled**: If scanning has been cancelled by the end-user. 

The method is composed of the following input parameters, contained inside `OSBARCScanParameters` structure:
- **scanInstructions**: The text to be displayed on the scanning reader view.
- **scanButtonText**: The text to be displayed for the scan button, if configured. `Nil` value means that the button will not be shown.
- **cameraDirection**: Indicates the camera to use to gather input. It can be `back` or `front`.
- **scanOrientation**: Indicates the scanning reader view orientation. It can be locked to `portrait` or `landscape` or adapted to the device's current orientation if the value is `adaptive`.
- **hint**: Indicates scan of a specific format (e.g. only qr code). `Nil` or `unknown` value means it can scan all.
- **cancelButtonAccessibilityLabel**: The accessibility label (alternative text) read by screen readers for the cancel button. `Nil` or empty value means no accessibility label is set.
- **torchButtonOnAccessibilityLabel**: The accessibility label read by screen readers for the torch button when the torch is on. `Nil` or empty value means no accessibility label is set.
- **torchButtonOffAccessibilityLabel**: The accessibility label read by screen readers for the torch button when the torch is off. `Nil` or empty value means no accessibility label is set.
- **vibrateOnScan**: Whether the device vibrates when a barcode is recognised or the scan button is toggled on. Defaults to `false` (no vibration); set it to `true` to enable the vibration.

The method returns a `OSBARCScanResult structure`, containing:
- **text**: The actual textual data that was scanned.
- **format**: The format that was scanned, or `unknown` if unable to determine.
