Because Git allows you to have multiple remote repositories, it’s possible to have a workflow where each developer has write access to their own public repository and read access to everyone else’s. This scenario often includes a canonical repository that represents the “official” project. To contribute to that project, you create your own public clone of the project and push your changes to it. Then, you can send a request to the maintainer of the main project to pull in your changes. The maintainer can then add your repository as a remote, test your changes locally, merge them into their branch, and push back to their repository.

1 The project maintainer pushes to their public repository.

2 A contributor clones that repository and makes changes.

3 The contributor pushes to their own public copy.

4 The contributor sends the maintainer an email asking them to pull changes.

5 The maintainer adds the contributor’s repo as a remote and merges locally.

6 The maintainer pushes merged changes to the main repository.

(Continuous integration server-Jenkins) Will be are designated maintainer

https://git-scm.com/book/en/v2/Distributed-Git-Distributed-Workflows#Integration-Manager-Workflow

Git Release Management
https://www.toptal.com/devops/guide-release-management-for-small-teams?utm_campaign=blog_post_guide_release_management_for_small_teams&utm_medium=email&utm_source=blog_subscribers
