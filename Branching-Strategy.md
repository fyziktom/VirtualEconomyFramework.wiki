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


![](https://ipfs.infura.io/ipfs/QmNX7eR9ZcpMiyoHnbsky6VXt363UcpFPvaGyYuZNghmFH)





**Branches - Feature**

![](https://ipfs.infura.io/ipfs/QmSYYnadov2GzfRRfduhk3Znj1TifGBpDrkyDoypAHL5b5)

 • Feature Branches will create from Develop branches.

 • Developer works on feature and commits once development completes.

 • Creates Pull Request (PR) and merges the code after review and approval.





**Branches - Release**

![](https://ipfs.infura.io/ipfs/QmNmxXVgvsjcNLgkQkWLEuuyj3Mz7cXZGF6Tmx1jcXDzXK)

• Changes will be moved to Release branch once the development is completed and has enough features for the release.





**Branching Strategy**

![](https://ipfs.infura.io/ipfs/Qmdtj1BXgzTzuiA436wCkLj7Ay8ZE6jAZznLFju3fEampB)

• Merge the released code with Develop branch





**Branches – Hot-Fix**

![](https://ipfs.infura.io/ipfs/QmeacjSduL3VPVjfNrQzDqiuW5VqzF3nawVUNhCquPz6qw)

• Hot-Fix Branch is created for any critical issues in Production.

• Fixes are merged back in to Main and Develop Branches.


**Branches Overview**

![](https://ipfs.infura.io/ipfs/QmdjMgNadn2eihKhfw5QsqygC8soqRwLigMW9qy7kUAuzL)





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
