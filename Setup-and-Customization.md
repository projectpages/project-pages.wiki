On the front page of the [Project-Pages Editor](http://projectpages.github.io/project-pages-editor/), click on "Edit Content" on the project-pages card.

![](https://github.com/projectpages/projectpages.github.io/blob/master/images/ProjectCard.PNG)

You should now see the core folder structure of your new instance. There are many more files and folders in the actual repository, but Project-Pages Editor masks any content that is not necessary for the everyday user. 

![](https://github.com/projectpages/projectpages.github.io/blob/master/images/folders.PNG)

For now, we will start with the following file:

![](https://github.com/projectpages/projectpages.github.io/blob/master/images/ConfigGile.PNG)

Click on this file to open it in the editor. You will see a long file filled with setup settings. Don't worry, you only need to change 3 lines here for a basic setup. File is formatted in a straightforward way: blue strings are parameter names, and black text is their value. So the following line:

```
title: Project Pages
```

is saying that the title of this project-pages instance is "Project-Pages". You can change this to any other name. Now lets break down this file in to three sections and examine their functionality.

## Site Settings

```
# Site settings
title: Project Pages
description: "An Integrated Scientific Blogging Template"
url: "https://projectpages.github.io"
```

This section is the only section you absolutely have to configure to use your blog. Here is what each value here corresponds to:

![](https://github.com/projectpages/projectpages.github.io/blob/master/images/settings.png)

So simply change these to:

```
# Site settings
title: TITLE OF YOUR BLOG
description: "DESCRIPTION OF YOUR BLOG"
url: "https://USERNAME/ORGANIZATIONNAME.github.io"
```
