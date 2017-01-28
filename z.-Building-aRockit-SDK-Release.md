These are the high level steps for creating a new Rockit SDK.  This is NOT for internal use only. Any .NET developer who understands git should be able to do this with these steps.  If you want to take this task for each new major release of Rock please contact the core team via our #developer channel on our Rock channel.

* Open the Rockit repo and pull the latest 
* Replace the existing Rock.x.y.z.nupkg and RockUpdate-x-y-z.x.y.z.nupkg files found in the App_Data folder with the ones for the upcoming release found here: https://github.com/SparkDevNetwork/Rock-UpdatePackageBuilder/tree/master/InstallerArtifacts
* In another project, open the Rock repo and checkout the release/hotfix branch you're going to build the SDK for.
* Use a compare tool to compare the Rockit RockWeb folder with the Rock RockWeb folder and update the Rockit SDK files accordingly (removing stuff no longer needed and adding missing stuff).
  1.  Carefully compare the Rockit SDK web.config file and manually merge the changes (except the machineKey/validation key -- keep that OUT of the Rockit web.config since the Rockit builder will create a unique one for each SDK).
  2. You may want to delete the entire Rockit "packages" folder and let VisualStudio/nuget re-fetch only the stuff that's needed.
  3. Sometimes you may need to uninstall/downgrade certain nuget packages (assemblies) to match what the Rock project is using.
  3. Verify the versions in the app.config and make appropriate changes.
  3. Try to build.
  4. Fix problems.
  5. Build, repeat as needed.
  6. Commit the Rockit (or submit a pull request)
  7. Tag the new branch
  8. Test by building a new custom Rockit SDK over at http://www.rockrms.com/Rockit
  