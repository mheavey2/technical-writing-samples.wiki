# Creating Heading and text

Welcome to the technical-writing-samples wiki!
Here is my text

## Creating a table

Here's a table:

| col1     | col2     |
| -------- | -------- |
| col text | col text |

### Files and Images

The place where you upload your files is not the same as where you write your documentation. You can either add an image to your repo and link to that or, you can use the attach files bar at the bottom of the wiki text editing window

![robin](https://github.com/mheavey2/technical-writing-samples/blob/main/robin.jpg)

### Creating a mail link

to create any link, use the format: [](). The square brackets contain the info/title you want displayed for the link and the parentheses contain the href link itself.

to create a mail link you simply prepend the href link with 'mailto:'

so for example: `[email@email.com](mailto:email@email.com)` will be displayed as [email@email.com](mailto:email@email.com) and the users email client will automatically open once this link is clicked.

### editing github wiki files locally

they're part of git repos so you can make changes locally & push to your repo using a git workflow

Once you've created an initial page on GitHub, you can clone the repository to your computer with the provided URL:

```shell
$ git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.wiki.git
# Clones the wiki locally
```

Once you have cloned the wiki, you can add new files, edit existing ones, and commit your changes. You and your collaborators can create branches when working on wikis, but only changes pushed to the default branch will be made live and available to your readers.
