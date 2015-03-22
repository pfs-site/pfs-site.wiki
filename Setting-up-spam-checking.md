Overview
========

The website projects includes a module to check comments using the Akismet spam check. This page describes how to set up the spam check.

The spam checking consist of two parts:
1. The comment is checked using the Akismet spam check service
2. The comment document may be published automatically if the comment is classified as ham (i.e. not spam)

The default action, if any errors occur or the spacheck service is not set up correctly, is to save the comment but not publish it.

Configuration
=============

Prerequisites
-------------

To use the Akismet spam check, you have to set up an account with [Akismet}(http://akismet.com/). This provides you with an API key, which is required for the configuration.

Set up the spam check
---------------------

To enable spam checking, you have to add the mixin node type `website:akismetcheck` to your repository's content folders. The configuration can be split over multiple nodes, depending on your setup. When a document is added to a specific folder, the spam check module looks at that node and all parent nodes to collect the configuration. Settings on lower level nodes override settings on higher level nodes.

Once the node type `website:akismetcheck` has been added to a node, the following properties can be set:

Property                  | Description 
------------------------- | -----------
website:akismetApiKey     | The API key for the Akismet API.
website:akismetHamAction  | The action taken for a comment clasified as ham
website:akismetSpamAction | The action taken for a comment clasified as spam (default: ignore)

The following actions are possible for ham:

Action  | Description
------- | ----------
publish | The comment is automatically published
request | A publication request is created for the comment

These actions are executed by setting the appropriate value for the autopublished module (see below).

The following actions are possible for spam:

Action         | Description
-------        | ----------
ignore         | The comment is saved but not published (default).
reject         | The comment is not saved.
recommendation | Following the [recommendation][1] of the Akismet spam check, the comment is either rejected or ignored.

The spam check is only executed if both the API key and the ham action are set on a node (and/or its parents).

The recommended setup is as follows:
* On the `content` node, set the API key
* On the node containing your comments, set the ham (and spam) action.

Set up the automatic publishing
-------------------------------

Nodes can be automatically published. This is not only usable by the Akismet spam check, but also by any other module.

All newly created comments are processed by the autopublisher module. It follows the instructions set on the node or any of its parent nodes, with lower-level nodes overriding the settings on higher-level nodes.

A node is processed if it or one of its parents has the node type `website:autopublish`. This node type enables the property `website:publishAction`, which can have the following values:

Value   | Action
------- | ------
publish | The node (document) is published.
request | A publication request is created for the node (document)
ignore  | No action is taken

The recommended setup is to add the node type `website:autopublish` to the `content`node of your repository, and then set the action to `ignore`. If nothing is set for a node, an error message is written to the log. These messages are avoided by the setup. If you want to publish all documents created under a certain node, you can set the appropriate value on this node.

If a node is ever unpublished, it will automatically get a value of `ignore`, so it will be disregarded by the automatic publisher in the future even if it is in a folder which is set to automatic publishing.

[1]: http://blog.akismet.com/2014/04/23/theres-a-ninja-in-your-akismet/