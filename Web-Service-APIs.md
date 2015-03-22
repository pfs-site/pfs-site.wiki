Web Services Documentation
==========================

http://www.onehippo.org/7_7/library/concepts/rest/restful-jax-rs-component-support-in-hst-2.html

Rest API for repository content
===============================

There is (currently) no API for the content in the repository. It can only be accessed via the page itself, or via the CMS authoring UI.

Special REST APIs
=================

The code for all REST APIs is found in the package org.pfs.de.services.

Documents
---------

There is an API do access document data. To this date, it can only be used to read and create comments. This API is available under the URL

    http://<host>/site/restapi/documents/<UUID>

The following operations are available:

Path                               | Method | Description
-----------------------------------|--------|------------
/documents/UUID/comments         | GET    | Read all comments which refer to the document identified by the UUID.
/documents/UUID/comments         | POST   | Create a new comment which will refer to the document identified by the UUID.
/documents/UUID/comments/UUID    | GET    | Get a single comment. The first UUID identifies the document, the second UUID identifies the comment.

The API uses the following response codes.

Code | Meaning
-----|--------
200  | Data read successfully.
201  | Data created successfully.
400  | Invalid input data.
403  | Operation not allowed on this document or document type
404  | Document not found
500  | Error on the server during processing

The comment can be read and posted in XML or JSON format. To get a specific format, either send the request with an appropriate HTTP header, or append the query parameter "_type=json" or "_type=xml".

Reading a single comment will return the follwing XML format. A list of comments will be wrapped in an additional <comments> tag.

~~~~~~~~~
:::xml
<comment>
   <leaf>false</leaf>
   <localizedName>comment-1</localizedName>
   <name>comment-1</name>
   <path>/content/documents/website/comments/comment-1/comment-1</path>
   <primaryNodeTypeName>website:commentdocument</primaryNodeTypeName>
   <canonicalHandleUuid>ae44ce6b-69d3-47fe-97bb-50a4c0e5728e</canonicalHandleUuid>
   <author>Martin</author>
   <date>2014-03-08T14:07:38.733+01:00</date>
   <link>http://www.martindreier.de</link>
   <text>This is a really cool article</text>
</comment>
~~~~~~~~~

Writing a comment requires the follwing format. The name and link tags are optional.

~~~~~~~~~
:::xml
<comment>
   <name>comment-4</name>
   <author>Martin</author>
   <link>http://www.martindreier.de</link>
   <text>This is a really cool article</text>
</comment>
~~~~~~~~~

Comments
--------

Comments can be read and created via a REST web service API. The API is available under the URL 

    http://<host>/site/restapi/comments/<UUID>

The following operations are available:

* **GET** Read a single comment identified by the UUID above.

The XML format of the comments is the same as in the documents API described above.

To create a comment, only a single comment tag may be posted. The following tags are required: