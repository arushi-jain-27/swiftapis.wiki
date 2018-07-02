# Welcome to the OpenStack Swift APIs wiki!

## Introduction

OpenStack Swift APIs allow us to perform the CRUD (create, retrieve, update, delete) operations on the object store. These APIs are implemented as a set of Representational State Transfer (REST) web services. We can use language-specific RESTful APIs to integrate our applications with Swift. The Object Storage API supports the standard, non-serialized response format, which is the default, and both JSON and XML serialized response formats.

The Object Storage system organizes data in a hierarchy, as follows:
Account - The top level of the hierarchy, defining a namespace for Containers.
Container - Defines namespace for Objects.
Object - Stores data content, such as documents, images and zip files, along with custom metadata.
The account, container, and object hierarchy are reflected in the resource path which is of the following format:
/v1/{account}/{container}/{object}
To hide the technical requirements and implementations of the Swift APIs from the business users, REST APIs created through Django-Rest-Framework act as an interface between Swift Object Storage and the End Users. The APIs process the data and parameters provided by the user and in turn forward the user requests to corresponding endpoints of the Swift APIs. As an instance, these APIs provide smooth access to object storage for registered users without requiring them to authenticate by specifically generating authorization tokens.
 
Open this collection in Postman  to view all requests for the Swift APIs (For Windows users, you will need Chrome extension for Postman)
[Postman Collection for Swift APIs](https://www.getpostman.com/collections/796b00f031097f4b0463)

