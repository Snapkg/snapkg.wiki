# How to contribute
Below are just a few of the ways that you can help with the project:

* **Package Development**

  - Package development involves developing and updating a package's sources (xml).
  - Package developers should work with package maintainers when updating a package.

* **Package Management**

  - Package management includes keeping a package's manifest.json up-to-date.

* **Core Development**

  - Core development is the development of Snapkg itself.
  - It includes designing and maintaining the Snapkg package and repository schemas.

* **Documentation**

  - Documentation includes creating/editing Wikis, README's, and tutorials.

* **Community Engagement**

  - Engaging with the community by helping new users on the issue tracker and Snap! forums is a great way to promote Snapkg.

* **Testing/QA**

  - Testing Snapkg and it's packages is one way to ensure a smooth experience for end-users.
  - Issues should be reported in the issue tracker.

* **Snapkg Repo Maintainers**

  - These are the people who are responsible for maintaining this repo on GitHub.

## Contribution Guidelines

Please keep the following guidelines in mind before contributing to the Snapkg repos:

* You *must* be the sole owner of any submissions

* Avoid Javascript blocks in the "default" repository (due to security concerns).

* Create new Github issues before adding new package additions, major schema changes, or significant bugs/features.

* Tasks created in the issue tracker should remain open until a package has its first release in its production repository or until the Bug, feature enhancement, etc. has been resolved/completed.

* Commits should be clear and concise and should reference a Github issue number if feasible.

## Packages

One way to contribute is by developing for and/or maintaining packages in the *default* or *js* Snapkg repositories. The goal of this section is to give you all of the information you need to contribute to these repositories by either contributing to an existing package, or by creating your own. Before reading through this guide, I highly recommend you read the wiki page on packages so that you understand the structure of a package.

### Authors

The two types of package authors are *maintainers* and *developers*. There are some subtle differences between the responsibilities of a package's developers and maintainers. In a lot of cases, the developer and the maintainer are the same person, but in other cases they may be different. In any case, there should always be at least one package maintainer and you should also plan to have at least 1 developer.

#### Maintainers 

Package maintainers are those who manage a given package in the Snapkg repositories. They are responsible for ensuring that the package's manifest.json file is up-to-date, submitting pull requests, etc.

#### Developers

Package developers are those who actually create the assets/blocks (sources) that are included in the package.

Package maintainers and developers should work closely during the initial development of the package.
 
> **Note:** You should have in mind at least 1 package maintainer and 1 package developer before creating your package.

### Planning

Before you get straight to work on creating or contributing to a package for Snapkg, it's important to put a little bit of thought and planning into your package. Now's also probably a good time to look around at other Snapkg packages if you haven't already.

Here are some things to keep in mind when planning your package:

* Define your package's goal.
* Identify the sources (blocks) to include.
  * Often times, it's better to include fewer blocks in a package.
  * What categories (ie. looks, motion, control, etc.) will the blocks use?
* Check for existing similar packages.
* Consider collaborating on existing packages.
* Determine package maintainers and developers.
* Evaluate if multiple smaller packages would be more effective.

By the time you're at this point of the guide, you should already have a good idea of what kind of blocks you'd like to add to the Snapkg repository, or you have decided to contribute to an existing package.

### Contributing to an existing package

If you've found a package that you'd like to contribute to, you should contact the package maintainers and let them know about the changes that you'd like to make to ensure that your plans align. The best way to do this is through the package's issue tracker, for example, https://github.com/Snapkg/snapkg/issues for the Snapkg package.


### Creating a new package

Submitting a package request is the first step that all packages must go through before a package is pushed to either the *default* or *js* repo. This will help to narrow in a scope for the package. It's also a good time for other contributors to provide feedback on your package.

#### Submitting a new package request

You can submit a new package request on the Snapkg Github issue tracker. Be sure to include "[pkg_req]" in the title to ensure that Github's automations correctly detect your issue as a package request. Also ensure you include the following information in the issue's body:

* **name**: The name of the package
* **authors**: Yourself and any other package authors
* **scope**: A description of the kinds of sources your package will provide
* **javascript**: Whether you plan on using Javascript in your package
* **sources**: A description of the sources that your package will provide. Include the block specs, type and categories where applicable.

Here's an example of a package request for creating a package to add blocks that allow for the creation of custom dialog boxes:

> **[pkg_req] Dialog Boxes**
> * **name**: dialog-boxes
> * **authors**: elfin8er (maintainer/developer)
> * **scope**: Blocks that allow developers to easily create custom popup dialog boxes
> * **javascript**: yes
> * **sources:**
>   * **acknowledge:** Opens a dialog box with just a single button. Inputs to customize header, body, and button text. Returns 1 after the button is clicked.
>     * reporter
>     * sensing
>     * 💬 Acknowledge with header: %&apos;header_text&apos; body: %&apos;body_text&apos; confirm: %&apos;confirm_text&apos; cancel: %&apos;cancel_text&apos;
>   * **confirm:** Opens a dialog box with confirm/cancel options. Inputs to customize header, body, and confirm/cancel text. Returns either 0 or 1 depending on the selected option.
>     * reporter
>     * sensing
>     * 💬 Confirm with header: %&apos;header_text&apos; body: %&apos;body_text&apos; confirm: %&apos;confirm_text&apos; cancel: %&apos;cancel_text&apos;

Once your package request is submitted, it will get the "package_request" label applied to it (assuming you correctly added "[pkg_req]" to your issue's title). During this time, other contributors may comment on your package request and make suggestions. Eventually, your package will be approved and the "package_approved" label will be applied to your package. Once your package is approved, a new Github repository will be created under the Snapkg org, and you and the other managers of your package will be given write-access to manage part of it. 