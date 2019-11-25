## Important Note
For security purposes the release of the Nexmo.Csharp.Client nuget package will be preformed by Nexmo personal only. Please Contact Steve Lorello at steve.lorello@vonage.com for details about obtaining credentials for nuget.org

## Prerequisites.

* Nuget CLI tool https://docs.microsoft.com/en-au/nuget/install-nuget-client-tools#nugetexe-cli - the CLI tool also must be loaded on your PATH
* Visual Studio 2019 16.3.2 +
* Developer packs for all .NET Versions supported by this SDK

## Release Process
When all content for release is merged into the master branch perform the following

1. Pull down the latest version of the master branch into your local repo.
2. Run All unit tests - ensure they are passing at 100%
3. Modify [Nexmo.Api.nuspec](https://github.com/Nexmo/nexmo-dotnet/blob/master/Nexmo.Api/Nexmo.Api.nuspec) - specifically you will modify the version tags to the appropriate version. See https://semver.org/ for guidance on versioning. You will also modify the contents of the releaseNote element - these notes will serve as the release notes insofar as Nuget is concerned. Push these changes to master.
4. Open Nexmo.Api.sln in Visual Studio.
5. Change build type to Release and build the solution.
6. In your terminal navigate to to ./nexmo-dotnet/Nexmo.Api/
7. Run the Command nuget pack Nexmo.Api.nuspec - This will produce a file Nexmo.Csharp.Client.x.y.z.nupkg where x.y.z will be the version you placed in the nuspec file earlier
8. Open [nuget](https://www.nuget.org/) in your browser
9. In the account drop down in the upper-righthand corner click upload package.
10. Upload your nuget package - review everything to ensure it's correct and click submit to release the package
11. Navigate to the Releases section of this repo [here](https://github.com/Nexmo/nexmo-dotnet/releases)
12. Click 'Draft a new release'
13. For Tag and Title put 'vx.y.z' where x.y.z are the major/minor/patch version of the nuget package you just released 
14. For Release notes put the release notes from the nuspec pacage - along with any other documentation you would like to include with the release
15. Click Publish Release
16. Et Voila! You have now released the Nexmo.Csharp.Client