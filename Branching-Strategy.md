# Branching Strategy for VEFramework



**Branching Strategy**

**Two Primary Branches**


Main – Reflects Production Ready State

Develop – Reflects the Latest state of Development

**Supporting Branches**

• Feature

• Release

• Hotfix





**Branching Strategy Overview**


![](https://github.com/mohanpaladugu/SampleProject/blob/main/Images/branching%20Strategy%20overview.PNG)





**Branches - Feature**

![](https://github.com/mohanpaladugu/SampleProject/blob/main/Images/Feature_Branch.PNG)

     • Feature Branches will create from Develop branches.

     • Developer works on feature and commits once development completes.

     • Creates Pull Request (PR) and merges the code after review and approval.





**Branches - Release**

![](https://github.com/mohanpaladugu/SampleProject/blob/main/Images/Release_Branch.PNG)

• Changes will be moved to Release branch once the development is completed and has enough features for the release.





**Branching Strategy**

![](https://github.com/mohanpaladugu/SampleProject/blob/main/Images/Merge.PNG)

• Merge the released code with Develop branch





**Branches – Hot-Fix**

![](https://github.com/mohanpaladugu/SampleProject/blob/main/Images/HotFix_Branch.PNG)

• Hot-Fix Branch is created for any critical issues in Production.

• Fixes are merged back in to Main and Develop Branches.


**Branches Overview**

![](https://github.com/mohanpaladugu/SampleProject/blob/main/Images/Branch_Overview.PNG)





**Setup branch Policy for Main Branch**

• Keep a high quality, up-to-date main branch.

• The code in your main branch should pass tests, build cleanly, and always be current.

• Requires a pull request to merge code. This approach prevents direct pushes

  to the main branch and ensures discussion of proposed changes.

• Add reviewers when a pull request is created. The added team members

   review the code and comment on the changes in the pull request.

• Requires a successful build to complete a pull request. Code merged into the

  main branch should build cleanly.







**Suggestions for Pull Request**

• Recommending 1 reviewers.

• Ensure enough details are provided in pull request description.

• Include a build of your changes running in a staged environment with your pull

request.
