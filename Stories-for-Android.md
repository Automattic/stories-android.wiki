
## Intro

Welcome to the Stories library! This guide explains how you can use the Stories library in your project.

The Stories library will provide your users with a single screen where they can create colorful slides using either their phone's camera or pre-existing media files as backgrounds, and attach comments using fancy fonts in a friendly and intuitive way.

<p align="center">
 <img src="https://cldup.com/wxMJksfsc0-3000x3000.png" alt="drawing" width="200" align="center"/>
</p>
<br/>

The Stories library is designed to have the least friction in integration, but still should be extensible. The provided UI has been entirely designed with an aim at covering the usual flows for creating image or video slides and adding them to an ordered arrangement we call a Story. Users can rearrange the order in which slides should appear, and add colorful text which they can resize and drag around intuitively.

The interface should be easy to navigate and is constrained to a single screen, which should make it easier for developers to integrate into their projects.

The output contract for the Stories library is the simplest common ground one could think of: the library will produce jpeg / mp4 files with the composition of added text / emoji. Given the common denominator is just a set of files, this loose integration contract imposes no requirements on your side with regards to how you should obtain or treat the resulting output in your project.

Metadata such as the slide arrangement, original background media used, text font used, positioning and sizing of added text is broadcasted on a simple data class named StorySaveResult via EventBus. Just registering to listen to these events will get you all the data you need in order to make sense of how the Story was created by the user, and will even allow you to serialize and save to retrieve later and let users return to editing from where they left off.

As a developer, you don't even need to worry about the internals (although you're welcome to dig in if you want to!), but persisting these result events will allow you to pass the information back to the Story composer to populate and edit previously created Stories.

Ready? Let's get started!



## Operating modes

There are three main states or modes in which the library can operate. These modes directly relate to the purpose and mission the user is going to be performing at each moment, which are different from one another, these being:

- Live preview / capture mode
- Story editing mode
- Error handling mode


### Live preview / capture mode

In this mode, the user is able to capture still images or record videos using the camera. The live preview allows them to see what the camera is capturing, and they can control what to do with simple intuitive gestures:

tapping once on the shutter control (big circle at the bottom part of the screen) will take a still image and return it to the Story editing mode as an added slide (appended to the right of existing slides)
They can record a video using tap and hold on the shutter control. Visual as well as vibrating feedback is given so the user knows the video started being recorded.

Videos are capped at 30 seconds in length. Currently, we only use autofocus when available. Also noteworthy, pinch to zoom is not available at the moment.

See [video here](https://cloudup.com/cRjDqyq_JUV).

Users can also benefit from the Flash state button (auto, on, off) which is available depending on the camera selected, and they can also flip to use the front camera and vice versa, using the flip button to the right of the shutter.

The button to the left of the shutter (labeled "Upload") is a direct link to the media picker, if a media picker is provided (it is mandatory, the app will crash on purpose when a media picker provider is not set).


### Story editing mode

This is the main mode, or the mode in which we expect the user to be spending most time in.

The Story editing mode screen is composed of two main parts:
- the Background surface manager
- the Story frame selector

The Story frame selector provides a seamless way to ehm, select slides (frames) that will be shown on the main part of the screen.

The Surface manager is a component of the library which handles quickly switching between static image background slides to video slides. Videos are played in an infinite loop, and they re-start each time the user taps on the selector to change slides.

The creation tools available here are:
- Pinch to zoom on the background image
- Add fancy text
- Pinch to zoom on added text
- Add emoji (currently disabled due to bugginess, but the provisions for it are mostly in place)

Watch this [short video here](https://cloudup.com/ccLcA1F96Ti) to see how these tools play together.


### Error handling mode

When the user is ready to save a Story to produce output, they'd tap on the check ✅ button on the top-right corner of the screen. Slides will be composed and saved to new files. The progress will be broadcasted with granular events so you can take action (or display progress if needed) at different points in time. The library already provides a foreground progress notification.

When something goes wrong in the saving process and a slide can't be saved, this will be indicated using an error notification as well as a snackbar (when a snackbar provider is set).

Tapping on an error notification, its quick action, or on the snackbar's action button will take the user to the Story composer (ComposeLoopFrameActivity) and put it in Error handling mode:

<p align="center">
 <img src="https://user-images.githubusercontent.com/6597771/77430395-e1080d00-6db9-11ea-862e-e25e47fd4d26.png" alt="drawing" width="600" align="center"/>
</p>
<br/>


The error handling mode has the following particularities:
- It focuses on solving errors
- It does not allow slide editing

The intent here is to either retry a failed save, or remove a slide completely. This is due to the fact that save errors are rather temporary (so an individual slide retry should work most of the time), or definitive (in which case, it only makes sense to remove the slide entirely and start over). Temporary errors are typically due to some combination of concurrency and device space availability, so most of the time things should be retriable.

Once all slides have been successfully retried (and thus, the whole Story is deemed as successfully saved), the Activity transitions from error handling mode to Editing mode again.


## API

### Glossary
Here are a few terms we use:
- A Story is a collection of slides, organized in a certain order.
- A Slide (or more commonly seen in code: StoryFrame) is a flattened media item, which is saved into some known media format such as jpeg (for static images) or mp4 (for videos).
- “Flattened” in this context refers to a background image / video plus any other views that were dropped on top (typically: text and emoji), all composed together in a new produced image or video file. The added views (emoji, text) in this newly produced media cannot be separated from it given they are now one unique image / video composition.
- Added Views: these are all the views that were added to an original background source (again typically: emoji and text).
- Background Source: the original image / video being used as a background for working on a Slide’s composition.

### Entry points

The Stories library main entry point is the abstract `ComposeLoopFrameActivity`. By implementing an Activity that extends from it and setting the mandatory providers and listeners, you'll be able to integrate it in your project in minutes. An example of this can be found in the [demo app here](https://github.com/Automattic/stories-android/tree/develop/app).

Given that the [`ComposeLoopFrameActivity`](https://github.com/Automattic/stories-android/blob/develop/stories/src/main/java/com/wordpress/stories/compose/ComposeLoopFrameActivity.kt) is central to the architecture, most of the actions and functionality can be triggered by means of the Android Intent system and a few modifiers as seen in the following section.

#### Intent Extras
- `EXTRA_LAUNCH_WPSTORIES_CAMERA_REQUESTED`
- `KEY_STORY_SAVE_RESULT`
- `KEY_STORY_EDIT_MODE`
- `KEY_STORY_INDEX` (see [`getStoryIndexFromIntentOrBundle()`](https://github.com/Automattic/stories-android/blob/21263ce37d10219b3f48dead1f815e3de8103e52/stories/src/main/java/com/wordpress/stories/util/BundleUtils.kt#L8))
- `requestCodes.EXTRA_MEDIA_URIS`

The **Live Preview / Capture mode** (implemented with [CameraX](https://developer.android.com/jetpack/androidx/releases/camera)) can be triggered by passing a boolean extra `EXTRA_LAUNCH_WPSTORIES_CAMERA_REQUESTED` to the ComposeLoopFrameActivity launching intent.

The **Error handling mode** will be automatically presented when a `KEY_STORY_SAVE_RESULT` is passed along with a serialized `StorySaveResult` object, and any of the frames in the Story is errored. The `StorySaveResult` object will contain all the information needed to populate the Story slides along with which slides were errored, so that the user can retry each one individually, or directly discard each slide individually. Error handling flows were designed as a core part of the library from the beginning.


Finally, the **Story Editing mode** can be launched in two ways:
- when passing a `KEY_STORY_SAVE_RESULT` serializable extra along with the intent, and all the slides in the Story have a successful saved result. The `StorySaveResult` will contain all the information to populate the Story slides.
- when passing a Story index (which should be already loaded in the StoryRepository) combined with the `KEY_STORY_EDIT_MODE` extra value set to true.


#### Providers and listeners

The library is designed to be extended via different java interfaces we generically called Providers, because the functionality will be provided externally via these interfaces. If these are set, these will be used in different ways and moments as explained below.

- **MediaPickerProvider (mandatory)**: this is an interface that serves the purpose of passing control to a media picker interface that is provided by the user of the library, in which the application user can select media that is finally going to be passed back to the Stories library, to be used as background for Story slides. The media picker on the other hand will be passing back a set of picked media URIs using the `EXTRA_MEDIA_URIS` extra in `onActivityResult()`. This extra can be passed in a plain intent and will be loaded in `onLoadFromIntent()` if  `startActivityForResult()` is not used.
- `SnackbarProvider` (optional): this interface will be used when the Stories library needs to express something to the user (for example, that a saving process has started or finished, did it finish with error or successfully, etc.). The Stories library falls back to using Toasts when a SnackbarProvider is not present.
- `AuthenticationHeadersProvider` (optional): use this interface if you need special HTTP headers to be sent along with image / video requests for background images being fed to the library to be used as Story frame backgrounds.
- `MetadataProvider` (optional): this is a joker provider; information passed through this provider will be sent along with the result events so the application can determine which results correspond to which application triggered action (or use it for whatever you need as well).
- `NotificationIntentLoader`  (optional). When saving a Story, the library will be calling this in the case of errors.
- `StoryDiscardListener` (optional): implement and set this listener to be informed of when the user discards either a single Frame or the entire current Story.
- `StoriesAnalyticsListener` (optional): called each time the text on a Story slide is changed.
- `NotificationTrackerProvider` (optional): called to track events for showing internal notifications (differentiates on shown, tapped, dismissed).
- `PrepublishingEventProvider` (optional): this is getting called each time the user taps on the check to save a Story. If you need to request metadata (such as a title for the Story) before saving, this is the hook to use.
- `PermissionDialogProvider` (optional): only used in the case the permissions needed by the library are permanently denied. Fill in your own dialog to be presented when called. Defaults to using a Toast if not.
- `GenericAnnouncementDialogProvider`: to be called in `onStart()` once. You can choose to make a generic announcement here.
- `setUseTempCaptureFile(boolean)`: just indicates whether CameraX captures will be saved using a temporary file or a file that can be broadcasted as available to use through the system (note these are not the final produced Story slides files).

The best way to see these in action is to check the [demo app](https://github.com/Automattic/stories-android/tree/develop/app).


### Output

The Stories library will end up producing media files that can be consumed as you wish. Given it produces one jpeg/mp4 file per Story slide, you can use it in whatever form you'd like, without any further need to process or understand other non-standard formats.

The information about how the Story was originally arranged by the user, along with the error/success state of each saving process is delivered via [`EventBus`](https://github.com/greenrobot/EventBus) using a simple abstraction which we called `StorySaveResult`.

#### 9:16 exports

The library optimizes output for viewing (consumption). The majority of devices out there are 9:16 or a taller variant of that and as such, we decided the simplest way is to standardize at 9:16.

At the same time, we're trying to offer a WYSIWYG kind of experience so, whenever possible, we try to accommodate things on the screen the same way things will be looking like when exported. This [piece of code](https://github.com/Automattic/stories-android/pull/649/files#diff-91f59362418d76a8a4362ad5c6801d7e1f754165385a34df2c6244e011678a5cR2045-R2079) reflects the decision tree we're using to decide where to anchor background images and whether or not to show a black area at the bottom to cover whatever is getting cut after exporting to 9:16 compatible formats.

- if the image being loaded matches the aspect ratio of the device screen, use `center_crop`. No parts would actually be cropped, given the matching aspect ratio it should fit  except the opaque bar given we're normalizing to 9:16 on export
- if the device is taller than 9:16, and the image is portrait just crop the bottom (showing the opaque bar)
- else, load with [`fit-center`](https://developer.android.com/reference/android/graphics/Matrix.ScaleToFit#CENTER) (black bars on the side that doesn't fit)



#### EventBus events

The `FrameSaveService` process will emit save progress signals for each of the Story’s slides through EventBus events.
(If you’d like to see more, take a look at [`StorySaveProcessor` in `FrameSaveService`](https://github.com/Automattic/stories-android/blob/b1affdf38d284f644ef905af166293167f78eafb/stories/src/main/java/com/wordpress/stories/compose/frame/FrameSaveService.kt#L272-L375) in the Stories for Android library).

We have these events for each frame:

- **`FrameSaveStart`**. Triggered each time a frame is about to start its saving process.
- **`FrameSaveProgress`**. Informed progressively as the save operation is performed.
- **`FrameSaveCompleted`**. This is broadcasted after a successful frame save.
- **`FrameSaveCanceled`**. This is currently unused, given we don’t offer user-triggered cancelation as of today
- **`FrameSaveFailed`**. This is an error in attempting to save a Story slide/frame.
- **`StorySaveResult`**. Once all frames have finished being processed, this event is issued with the overall result and also an array of results for each contained frame.

There is also a subtlety: the static image slides will get a start event and then a complete or failed event, but no intermediate progress reports given we don’t really have much progress to inform about; the process is snappy with these. Progress events are mostly there for lengthier operations such as video composing and processing.

You should be able to register to listen to any of these events and do what you need in your app.



## Architecture

### Components

1. Abstract Activity (ComposeLoopFrameActivity)
2. Background Surface Manager
3. Mp4composer
4. PhotoEditor
5. CameraX
6. FrameSaveService / FrameSaveManager
7. StoryRepository / VM
8. TextStyleGroupManager

[DRAW DIAGRAM]

#### ComposeLoopFrameActivity

This abstract class is an Activity that will let you use the library right away. It provides the essential UI and enables interaction between the user and the library.


#### BackgroundSurfaceManager

If the ComposeLoopFrameActivity is central to using the library within an Android application, I'd argue the BackgroundSurfaceManager is the brain of it all. It provides a way in which the background surface can be reused for both Live preview, camera recording and Video playback, and allows for quick switching between static image background slides and video background slides.

#### mp4Composer and PhotoEditor
Based on external libraries, we've decided to make our own forks and incorporate them within the Stories library, adapting them to our needs.
The mp4composer library is used to compose videos, allowing us to print our AddedViews on top of each video frame.
The PhotoEditor library is in the heart of the creation process and allows adding views on top of a background image. We extended it to support background videos and quick switching through the BackgroundSurfaceManager, usage of different fonts and so on.

#### CameraX
Google's CameraX library is the recommended approach for camera apps to deal with camera hardware. We use it for live preview / capture mode.
Important note on this: as of the time of writing (May 2021) we're stuck with version [`alpha-06` of the library](https://developer.android.com/jetpack/androidx/releases/camera#camera2-core-1.0.0-alpha06), given the `VideoCapture` use case is still in development and alpha06 was the version that offered best results for us. See this open draft PR for more information on the state of things with regards to CameraX upgrades.


#### FrameSaveService / FrameSaveManager

The process of saving all the frames in a Story is encapsulated in the FrameSaveManager, which is run within the context of an Android foreground Service called FrameSaveService.


#### StoryRepository / VM
In our MVVM we currently have a simple in-memory singleton that acts as StoryRepository. Given Stories only make sense as long as they're being created or edited, this repository doesn't have persistence or networking capabilities. It is up to the application developer to persist a Story's data, which is accessible through the StoryRepository class.

#### TextStyleGroupManager
This component is in charge of handling everything related to Text Style. The fonts are preloaded and requested up front upon application startup, so these are available by the time the user needs them.

### Flows
1. Editing
2. Saving
3. Error Handling
4. Camera live preview / capturing



[EXPLAIN FLOWS]

#### Editing
Editing is the mode

## FAQ

##### What's the Stories library?
The Stories library is an Android library which provides your app users with a single screen where users can compose and edit colorful slides. It was originally designed for WordPress for Android, but can be used in your project as well.


##### How can I view Stories?
The Stories library is a creation tool, but not a viewing tool. The viewing experience for the Story itself is not part of the library yet, but since the output is a collection of simple media files, you can build your own viewing experience.


##### Is there an iOS counterpart?
	On iOS we're using Kanvas (https://github.com/tumblr/kanvas-ios). While this is not a 1:1 translation of the Stories library, it provides most of the composing tools needed in order to get creative. On iOS, the Stories arrangement is being handled elsewhere in the WordPress for iOS app. The good thing is WPiOS is open source, and Kanvas has recently been released as open source as well. 

##### Why CameraX?
At the moment of writing, there were 2 broad options: Camera2 API and CameraX (which is actually a library that wraps and hides some of the complexities of Camera2 API). We allow using one implementation or the other in our CameraBasicHandling class, but ultimately we stick to CameraX as that's the platform recommendation.
Important note on this: as of today (May 2021) we're stuck with version alpha-06 of the library, given the Video capture use case is still in development and that was the version that offered best results for us. See this open draft PR for more information on the state of things regarding CameraX upgrades.

##### Why are exports 9:16?
	Given this tool allows your users to create media they'll want others to consume, we optimized the output for viewing (consumption). The majority of devices out there are 9:16 or a taller variant of that and as such, we decided the simplest way is to standardize at 9:16.

##### Will you add more fonts?
Fonts are downloadable for the most part and should be easily extendable with some tweaks on the library side. For now there are no plans to add more fonts.

##### What license is this library released under?
	This library is open source and is released under GPLv2 (https://github.com/Automattic/stories-android/blob/develop/LICENSE) 

##### Where is it being used?
Currently, this library is being used in the WordPress for Android open source project. You can see the announcement here. The github project for WordPress for Android is here.


