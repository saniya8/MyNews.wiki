Release date: 06-April-2025

Version: 1.5.0

Our final release! No feature changes, just cleaning up code, reorganizing files, and adding in more unit tests.

What's new:
* **Code Reorganization**: thorough implementation of the MVVM model, adding onto the preexisting implementation in previous versions. Clearly separated the service and model layers.
* **Unit Tests**: 
  - Unit tests for ViewModels in the test folder using Mockito
  - Unit tests for the RepositoryImpls that use APIs in the test folder using Mockito
  - Unit tests for the RepositoryImpls that interact with firebase in the androidTest folder, using real production data in Firestore
* For feature changes, review Version 1.4.0

Issues

* [Issues List](https://git.uwaterloo.ca/m49ye/team-102-5/-/issues/?sort=created_date&state=all&first_page_size=100)

Installer

* [MyNews-Version-1-0-5.apk](https://git.uwaterloo.ca/m49ye/team-102-5/-/blob/main/project/releases/MyNews-Version-1-0-5.apk?ref_type=heads)