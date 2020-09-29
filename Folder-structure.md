What's the deal with all of these folders, and what is contained therein? For starters, the project uses the [MVVM design pattern,](https://github.com/zooniverse/galaxy-zoo-touch-table/blob/master/docs/arch/adr-3.md) which is common amongst Windows Presentation Foundation (WPF) projects. That will help you get an idea of the models, views, and view models. But let's quickly go over each folder.

From the [root](https://github.com/zooniverse/galaxy-zoo-touch-table/tree/master/GalaxyZooTouchTable/GalaxyZooTouchTable) project folder

### Behaviors
This folder contains a few custom UI behaviors I had to create to override some default WPF event handlers. Ex: `TapBehavior` redefines a completed event as being a touch down **and** a touch up on a UI element. Previously, WPF defined it solely as a touch up. 

This folder also contains the "secret sauce" multi-touch events that I had to create to allow the table to work better with many users at once. Take a look at the `UIElementDragBehavior` and `UIElementDropBehavior` behaviors. They contain some of the magic that allows users to reliably drag galaxies onto their workspace without another user's touch event canceling the action.

### Converters
This folder contains some code that performs custom logic to determine a value; often times a styling element. For example, the [`ProgressWidthConverter`](https://github.com/zooniverse/galaxy-zoo-touch-table/blob/master/GalaxyZooTouchTable/GalaxyZooTouchTable/Converters/ProgressWidthConverter.cs) is [used](https://github.com/zooniverse/galaxy-zoo-touch-table/blob/4baa0d6f9f7e5a718b92fe8f23eec2b20142f629/GalaxyZooTouchTable/GalaxyZooTouchTable/Views/ClassificationSummaryView.xaml#L138) in the answer summary screen to determine how much of a percentage each answer is out of all answers. For example, if 7 users out of 21 said the galaxy was a spiral, this converter would spit out 33%.

### Fonts
Not too complicated here. Just the fonts for the touch table. I'd also note that each `FontFamily` is called [like so](https://github.com/zooniverse/galaxy-zoo-touch-table/blob/fdb253a80b8010b3a50ca2713e7b995b8aa462c6/GalaxyZooTouchTable/GalaxyZooTouchTable/Views/Centerpiece.xaml#L175) and each font must be imported into the GalaxyZooTouchTable.csproj folder [like so](https://github.com/zooniverse/galaxy-zoo-touch-table/blob/cdb557d3be489662f8f07f1cd1edfd176f89fb4a/GalaxyZooTouchTable/GalaxyZooTouchTable/GalaxyZooTouchTable.csproj#L414).

### Images
Static images in the touch table. Assets are imported like fonts above. Don't forget to [import](https://github.com/zooniverse/galaxy-zoo-touch-table/blob/cdb557d3be489662f8f07f1cd1edfd176f89fb4a/GalaxyZooTouchTable/GalaxyZooTouchTable/GalaxyZooTouchTable.csproj#L378) the image into the project folder and also reference it in an image [source](https://github.com/zooniverse/galaxy-zoo-touch-table/blob/f95cdf7647f37a8dd9550f8e3e533a6f3c84d211/GalaxyZooTouchTable/GalaxyZooTouchTable/Views/CloseConfirmation.xaml#L97).

### Lib
There's a lot going on here, and it could probably be reorganized a bit. Think of this like a "helpers" folder as in some of our JS repos, although this contains other code too. The folder contains the [`Log`](https://github.com/zooniverse/galaxy-zoo-touch-table/blob/f95cdf7647f37a8dd9550f8e3e533a6f3c84d211/GalaxyZooTouchTable/GalaxyZooTouchTable/Lib/Log.cs) class responsible for logging whenever the app opens and closes. There are also enums, some are titled as such (ex: `CardinalDirectionEnum`); however, others are not (ex: `WorkspacePositions` and `RingNotifierStatus`). This also contains the [`Messenger`](https://github.com/zooniverse/galaxy-zoo-touch-table/blob/f95cdf7647f37a8dd9550f8e3e533a6f3c84d211/GalaxyZooTouchTable/GalaxyZooTouchTable/Lib/Messenger.cs), which is an important class that helps view models communicate with one another.

### Models
This is the "M" in "MVVM." These models contains just the properties of several items in the code. While each Model _should_ have a corresponding View and ViewModel, I started some of this work while learning about MVVM, so the code doesn't always reflect that. Any model you see here with an "I" (ex: `IClassificationPanelViewModelFactory`) is an interface that is likely defined as such to help in testing.

### Properties
Most of these files were created with the first commit. However, the `app.manifest` was created when the .NET client was incorporated to the project. It's not likely these files will be touched too often.

### Services
This is an important folder that handles all communication with other services such as Caesar (GraphQL), third-party satellite/cutout services (Sloan and DECALS surveys), Panoptes, and the local database. Again, all of the `I` prefixes denote interfaces and are helpful when setting up testing.

I'll note here that the [`CutoutService`](https://github.com/zooniverse/galaxy-zoo-touch-table/blob/f95cdf7647f37a8dd9550f8e3e533a6f3c84d211/GalaxyZooTouchTable/GalaxyZooTouchTable/Services/CutoutService.cs) does some work to optimize the call.

Check out the `GetSpaceCutout` [function](https://github.com/zooniverse/galaxy-zoo-touch-table/blob/f95cdf7647f37a8dd9550f8e3e533a6f3c84d211/GalaxyZooTouchTable/GalaxyZooTouchTable/Services/CutoutService.cs#L87).
1. First we prioritize getting the cutout (background space image) from the [DECaLS](https://www.legacysurvey.org/decamls/) survey since that is also where many of our subject images come from. If's important to note that these cutouts are returned as squares, so we must stitch them together and use three images for the background. However, if that is down, we switch to...
2. Secondly, we try [Sloan](http://skyserver.sdss.org/dr16/en/home.aspx) (SDSS), which also has a sky survey we can fetch images from. Sloan's api is a bit more flexible and can return a rectangle image which fits nicely into our background. 

[`LocalDBService`](https://github.com/zooniverse/galaxy-zoo-touch-table/blob/master/GalaxyZooTouchTable/GalaxyZooTouchTable/Services/LocalDBService.cs) also contains all the queries for fetching subjects based on their RA/DEC positions in space.

### Styles
This isn't a huge folder, but it contains styles for buttons commonly used throughout the app as well of color constantly that are referenced numerous times. Many of the view styles are contained within the view itself. Eg: Notice how the `CloseConfirmation.xaml` have it's own [resources](https://github.com/zooniverse/galaxy-zoo-touch-table/blob/master/GalaxyZooTouchTable/GalaxyZooTouchTable/Views/CloseConfirmation.xaml#L12) section that contains styling for that element. Elements can be styled this way within the element itself, or it can reference a common element [like so.](https://github.com/zooniverse/galaxy-zoo-touch-table/blob/c117842865de3ec3e859ba73828f5d7b5307564b/GalaxyZooTouchTable/GalaxyZooTouchTable/Views/DropZone.xaml#L26)

### ViewModels
This is probably the most important folder that contains a lot of the app logic. This is where you'll find some of the functionality for the classifiers, users, and galaxies. Every view model here inherits from the `ViewModel` base class. Also, it's important to note that view models must have the ability to update their properties in a way that can be reflected in the UI. This is why view model properties sometimes have the [following](https://github.com/zooniverse/galaxy-zoo-touch-table/blob/master/GalaxyZooTouchTable/GalaxyZooTouchTable/ViewModels/ClassificationPanelViewModel.cs#L108) definition:
```
public bool ClassifierOpen
{
    get => _classifierOpen;
    set => SetProperty(ref _classifierOpen, value);
}
```
The `SetProperty` definition above is available from the `ViewModelBase` and allows the UI to get the update. Without this definition, the UI would not register any property changes.

### Views
As it says, the contains all the views for the app, which are all written in XAML. This can be a difficult structure to wrap your mind around, especially since each XAML also has an accompanying `.cs` file. For the most part, that `.cs` file will not be used; however, some [files](https://github.com/zooniverse/galaxy-zoo-touch-table/blob/master/GalaxyZooTouchTable/GalaxyZooTouchTable/Views/MainWindow.xaml.cs) do make changes to the file to attach a Data Context (view model) or attach event subscriptions.

It's also important to note that a lot of styling and "triggers," which should determine styling based on a property. For example, the visibility of [this](https://github.com/zooniverse/galaxy-zoo-touch-table/blob/master/GalaxyZooTouchTable/GalaxyZooTouchTable/Views/StillThereModal.xaml#L23) UI element is determined by the `IsVisible` property on the `StillThereViewModel`.