# PhotoLegacy Suite

The **PhotoLegacy** solution is a multi-application system for organizing, indexing, exploring, and printing a large family photo archive.

It consists of:

- **BuildPhotoIndex** – Scans folders and builds/incrementally updates an inverted index of file paths and comment metadata.
- **QueryPhotoIndex** – Command-line tool that queries the index to do searches and can supply a dump of the index for debugging.
- **PhotoExplorer** – MFC application for browsing folders, photos, and viewing/editing metadata and creating labeled versions of those photographs.
- **PhotoPrinter** – Tool for generating high-resolution photo albums based on folder ranges, metadata, and optional queries.
- **Common Library** – Shared code for index I/O, metadata structures, and utility classes.

# Folder Structure of the Photographs

The following is an example of a working folder:

- **Photographs** (working folder)
  - **1800 to 1970 A -- Block Family Ancestors** (book folder)
      - **1800** (entire century because there are so few photographs)
      - **1900** (a decade of photographs)
          - 1900 Amelia's Paternal Grandparents
          - 1900 Koelemay Family at Orange Hotel
          - 1900 Main Street Nederland
          - 1900 Phineas and Jeremiah Smith
          - 1900 Sarah Jane Sweeney Staffen Block
          - 1900 Sweeney Siblings
          - 1900 Will Block Rice Field Laborers
          - 1900 Willie Crain and Ella Sweeney
          - 1901 Will Block Rice Farm
          - 1901 Will Block Rice Farm 1
          - ...
          - 1909 Nicanor Cantu Family Photo
          - 1909.03.30 Sarah Jane Sweeney and Robert L. Staffen Wedding
      - **1910**
      - **1920**
      - **1930**
      - **1940**
      - **1950**
      - **1960**
      - **1970 A**
  - **1970 B to 1980 A -- Our Early Years** (next book folder)

Folders and images are named with a leading date (YYYY.MM.DD) to insure they are sorted chronologically. Books built from this structure can be purely chronological to cover a time period and optionally filtered with a query string to limit the content to information found in the Comment metadata.

# Folder Structure Illustrated in Photo Explorer

1. Working folder is called **Photographs**.
2. The next level is the book folder: 1800 to 1970 A -- **Block Family Ancestors**.
3. Under the book folder are year or decade folders depending on the number of photographs you have: **1900** in this image.
4. The last level contains album folders: **1901 Will Block Rice Farm**

![Photo Explorer](https://github.com/wtblock/PhotoLegacy/blob/master/Images/PhotoExplorer.jpg)

Album folders contain the information at the top of the properties panel and are stored in a `.album` file in XML format:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<Album>
	<Title value="1901 Will Block Rice Farm" type="string" />
	<Comment value="" type="string" />
	<Location value="Port Neches, TX, USA" type="string" />
	<Date value="1901:01:01 00:00:00" type="string" />
	<Artist value="" type="string" />
	<Copyright value="" type="string" />
	<Software value="" type="string" />
	<Keywords value="" type="string" />
</Album>
```

Depending which toolbar buttons are checked (orange in the screen shot represent checked items), album information can easily be copied into the selected image's metadata.

# Example PhotoPrinter Document

The PhotoPrinter is designed to compile all your efforts in labeling and arranging photographs into books suitable for publication on Kindle. These books are formatted with letter-sized pages and margins that comply with Kindle's guidelines. Once the book's content is specified by completing the properties, a cover page is generated, a table of contents is created, pages are rendered, and the property panel displays a list of pages, enabling the user to easily navigate the entire document. The final step is to export the book as a PDF file, which can then be uploaded to Kindle.

![Photo Printer](https://github.com/wtblock/PhotoLegacy/blob/master/Images/PhotoPrinter.jpg)

This example shows the structure of a `.PP` PhotoPrinter document and the fields used to generate a photo book.

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<PhotoPrinter>
	<Title value="Block Family Ancestors" type="string" />
	<Subtitle value="Photographs Collected by W. T. Block of Our Family" type="string" />
	<Publisher value="William T. Block III, Publisher" type="string" />
	<ISBN value="ISBN: 9798287035891" type="string" />
	<Copyright value="Copyright © 2025, by William Block, All rights reserved." type="string" />
	<Description value="My father, W. T. Block, Jr., dedicated countless hours to crafting photograph albums for each of his four children. He accomplished this task without the convenience of a computer, which meant he had to type labels for every single photograph and create duplicates by photographing them with a 35mm camera, then getting multiple prints developed. This book serves as my tribute to his efforts and ensures that my children can access all of his creations. By publishing it with an ISBN number, the information will be accessible to even more distant relatives, allowing his legacy to reach a wider audience." type="string" />
	<StartFolder value=".\1800 to 1970 A -- Block Family Ancestors\1800" type="string" />
	<EndFolder value=".\1800 to 1970 A -- Block Family Ancestors\1970 A" type="string" />
	<ExportFolder value=".\Books\" type="string" />
	<ExportPages value="" type="string" />
	<ExportDPI value="400" type="string" />
</PhotoPrinter>
```

The user does not see the underlying XML but fills in this information in a property panel illustrated on the left side of the screen shot above. 

> The three folder definitions: Start, End, Export Folders, use relative notation by beginning with a `dot backslash`. If the entire working folder (Photographs in these examples) are copied to another computer, cloud drive, or SSD, everything will continue to work in the new location.

After the book is created, there are multiple methods of exporting the book:

* Printing to a printer or PDF print driver.
* Exporting page images and letting scanner software create a PDF.
* Having Photo Printer export a PDF file directly.

The books follow Kindle rules with mirrored margins and are limited to letter size pages (8 1/2 x 11 inches).

# The Working Folder

The following is an simplified example of a real working folder.

```
(Folders of images)
1800 to 1970 A -- Block Family Ancestors
1970 B to 1980 A -- Our Early Years
1982 to 1991 -- A New Generation of Blocks
...

(Photo Printer book documents)
A New Generation.pp
Block Family Ancestors.pp
Our Early Years.pp
...

(Folder of exported books)
Books

(Folder of executables)
bin

(The binary index of photographs)
PhotoIndex.phix

(Command files for launching programs to insure they run in this working folder)
BuildPhotoIndex.cmd
PhotoExplorer.cmd
PhotoPrinter.cmd
QueryPhotoIndex.cmd

(Special command for backing up your work to the cloud, another folder, or and SSD)
SynchPhotos.cmd
```

The `bin` folder is a **working deployment folder** under the working folder root, containing EXEs and runtime DLLs. The working folder contains command files that point to the executables in the bin folder to ensure the applications are running in the root folder containing the folders of photographs. 

> This is important so documents to create books can use relative paths to allow the data to be backed up to SSDs and cloud storage and not be tied to absolute pathnames.

# Conclusion
This is just an introduction to the Photo Legacy applications and detailed documentation will follow shortly.