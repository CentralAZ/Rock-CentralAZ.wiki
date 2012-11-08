Rock is using a branching model [described by Vincent Driessen](http://nvie.com/posts/a-successful-git-branching-model/) now called Gitflow.  You can read more about Gitflow and Vincent’s corresponding Git extensions on the GitHub [git-flow](https://github.com/nvie/gitflow/#readme) project.  There is also [a good 6 minute high-level overview video](http://buildamodule.com/video/change-management-and-version-control-deploying-releases-features-and-fixes-with-git-how-to-use-a-scalable-git-branching-model-called-gitflow) if Gitflow is new to you.

[[Attachments/Git-Branching-Strategy/gitflow-diagram.png]]

Once you have an understanding of Gitflow, read our [[Git Branching document|Attachments/Git-Branching-Strategy/GitBranching.pdf]] which describes in detail exactly how we want you to operate.

## Branch Naming Conventions
    Type | Format | Example
    ---- | ------ | -------
    Feature | feature-[your_initials]-[name-of-feature] | feature-drt-add-campus
    Release | release-[version-number] | release-1.0
    Hotfix | hotfix-[version-number] | hotfix-1.0.1
    Custom | custom-[organization domain] | custom-ccvonline
