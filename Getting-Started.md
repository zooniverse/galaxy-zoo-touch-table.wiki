So, it's time to work on the touch table, and you've never started the program, worked in C#, or have much familiarity with the code base. What should you do just to get the program running?

You'll likely reference some materials in the Google Drive Touch table [folder.](https://drive.google.com/drive/u/0/folders/1PW2q_RMxxxEr0ycdYrh31gwZhppup7al)  
You can find this folder via a shared folder: Science Engagement & Visualization -> Touch Table

1. Skim over the [ADRs](https://github.com/zooniverse/galaxy-zoo-touch-table/blob/master/docs/arch/README.md) and [Wiki](https://github.com/zooniverse/galaxy-zoo-touch-table/wiki) for a sense of some gotchas or terms you should be familiar with.
1. Make sure you're on a computer with Visual Studio Community, a touch screen, and a 16:9 resolution. More info [here](https://github.com/zooniverse/galaxy-zoo-touch-table/wiki/Setting-Up-Your-System-for-Review)
1. Open the project in Visual Studio Community
1. Try to run the app with the "play" button. You may be an `unable to find manifest signing certificate...` error. Info on that [here.](https://github.com/zooniverse/galaxy-zoo-touch-table/wiki/Setting-Up-Your-System-for-Review) In short, uncheck "Sign the ClickOnce manifests" on the properties page (Project Properties -> Signing -> Sign the ClickOnce manifests). This security setting is unnecessary during review since you won't be deploying, but the project fails to build without the manifest, hence tell the project this is unnecessary.
1. Pull the local database file `GZ_Staging_Subjects.db` onto the computers Documents folder from Google Drive File Stream via the computer local system or signed into Google Drive. See folder above. You need a Zooniverse account to access this. 
1. Note, you should be able to toggle the environment (Staging or Production) in Visual Studio Community using the dropdown next to the play button.