This page is one of the basic user workflow documentation pages. It can give orientation how the sw360 can be used - as guidance or orientation. There is no particular need to follow these workflows, it is just one way. Workflows are shown as flow charts.

### Create Component and Release

So, the user would like to create an entry for zlib-1.2.8 for example in sw360. The main thing to know (see page basic concepts)is that sw360 separates releases from components: the release is the zlib-1.2.8 but the component is the zlib. By this approach, components as a kind of container type in sw360, holding several releases.

Therefore, for a new component the user needs to create a component entry first, and then add a release to it. Just adding a release will not work. If a component with a different release already exists, the users add a release to the existing component.

The intended roles for this can be a developer that would like to start caring for an OSS component or release. In addition a project owner / project owner can care for the components and releases part of the product or process.

![worklfow-adding-component-and-release-to-a-project](https://github.com/sw360/sw360portal/wiki/images-workflow/worklfow-adding-component-and-release-to-a-project.png)

### Create a Project

A project is a structure to keep track on releases inside project, as well as other projects. As for the integration case with the OSS software FOSSology, the project view allows for an overview, which of the used components have been analyzed with FOSSology already.

A project it self does not need much information, it is just about the name and the version. Note that some of the information is like to be set at that time:

* Visibility level
* Project contacts
* Important Dates for the project

![worklfow-adding-project](https://github.com/sw360/sw360portal/wiki/images-workflow/worklfow-adding-project.png)