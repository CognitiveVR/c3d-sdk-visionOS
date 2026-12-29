# The Cognitive3D SDK for visionOS

Welcome! This SDK allows you to integrate your visionOS applications on Apple Vision Pro with Cognitive3D, which provides analytics and insights about your VR/AR/MR project.  In addition, Cognitive3D empowers you to take actions that will improve users' engagement with your experience.

## Quickstart

Add the SDK to your app as described below, then follow the getting started guide in our documentation.

## Adding the SDK to your app

- **As a local Swift package:** download `Cognitive3DAnalytics.zip` from the [latest release](https://github.com/CognitiveVR/c3d-sdk-visionOS/releases/latest) and unzip it into a subfolder of your project. In Xcode, add that folder as a local package. It holds the framework and its `Package.swift`.
- **As source:** clone this repo and add `Cognitive3D-Analytics-core.xcodeproj` to your workspace.

Adding this repo's URL as a remote Swift package is not supported. Do not use the framework committed under `Build-Cognitive3DAnalytics/`: it is older than the current release.

To build the framework yourself, run `./build_xcframework.sh`. It replaces the contents of `Build-Cognitive3DAnalytics/` with a new framework and `Package.swift`.

## Cognitive3D Documentation

The documentation explains how to integrate the SDK, track your users' experience, and how to export your scene to view on Cognitive3D.com.

[Go to the Docs](http://docs.cognitive3d.com/visionos/get-started/)
