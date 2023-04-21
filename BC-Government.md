![image](https://user-images.githubusercontent.com/87393930/233500001-d4a44298-b7ce-4282-80b4-4cab26999e34.png)

# **On this page:**
* [File Upload](#File-Upload)    
* [Business Name Search](#Business-Name-Search)
* [BC Address](#BC-Address)



## File Upload
The CHEFS form builder has a 'File Upload' component. This allows someone to attach files or documents when submitting the form.

In this section:
* [Configuration options](#Configuration-options)
* [File Storage](#File-storage)

![File Upload Component](images/file-upload-1.png)

> **Note**: The max size per file for upload is 25MB.

### Configuration options

- Multiple files
- Add a label describing the Type of file you want people to upload (eg: 'resume' or 'cover letter')
- File Pattern - we encourage you to enter a list of the allowed file extensions. (For example: `.docx, .doc, .pdf`)
  
> **Note**: File Uploads are limited to forms that use IDIR or BCeID access. This is for security reasons. We’re looking into ways we can allow file uploads on public forms in a future release.

### File Storage

Files uploaded via a CHEFS form are saved to a designated space in **Object storage**. The Object Storage Service is for Ministry and Greater Public Sector clients to store data as objects using standard protocols including S3, NFS, and HTTP. It provides a scalable, secure, fully managed object storage platform with high availability and enterprise features.
## Business Name Search
## BC Address