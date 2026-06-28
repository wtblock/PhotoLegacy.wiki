# PhotoLegacy Suite

The **PhotoLegacy** solution is a multi-application system for organizing, indexing, exploring, and printing a large family photo archive.

It consists of:

- **BuildPhotoIndex** – Scans folders and builds a simple index of file paths and comment metadata.
- **QueryPhotoIndex** – Command-line tool that searches the index by plain text in the Comment field.
- **PhotoExplorer** – MFC application for browsing folders, photos, and viewing/editing metadata and creating labeled versions of those photographs.
- **PhotoPrinter** – Tool for generating high-resolution photo book pages based on folder ranges, metadata, and optional queries.
- **Common Library** – Shared code for index I/O, metadata structures, and utility classes.

The `bin` folder is a **working deployment folder** under the working folder root, containing EXEs and runtime DLLs. It is **not** part of the Visual Studio project structure. The working folder contains command files that point to the executables in the bin folder to ensure the applications are running in the root folder containing the folders of photographs. This is important so documents to create books can use relative paths to allow the data to be backed up to SSDs and cloud storage and not be tied to absolute pathnames.

The following is an example of a working folder:

- **Photographs** (working folder)
  - **1982 to 1991 -- A New Generation of Blocks** (book folder)
    - **1982 through 1991** (years covered by the book)
      - **1982**
        - 1982.08.03 Delta Baby Shower
        - 1982.09.20 Mary Beth at Two Weeks
        - 1982.10.15
        - 1982.11.05
        - 1982.12.25 Christmas
      - **1983**
      - **1984**
      - **1985**
      - **1986**
      - **1987**
      - **1988**
      - **1989**
      - **1990**
      - **1991**

Folders and images are named with a leading date (YYYY.MM.DD) to insure they are sorted chronologically. Books built from this structure can be purely chronological to cover a time period and optionally filtered with query string to limit the content to information found in the Comment metadata.

# Example PhotoPrinter Document

This example shows the structure of a `.PP` PhotoPrinter document and the fields used to generate a photo book.

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<PhotoPrinter>

  <Title value="A New Generation of Blocks" type="string" />

  <Subtitle value="Our Children are Born in this Decade" type="string" />

  <Publisher value="William T. Block, Publisher" type="string" />

  <ISBN value="ISBN: 9798287517670" type="string" />

  <Copyright 
      value="Copyright © 2025, by William Block, All rights reserved."
      type="string" />

  <Description 
      value="A Decade of Love

A decade unfolds in laughter and light,
Tiny fingers wrapped around ours so tight.
From first steps wobbly to hearts running free,
Each moment a memory, as vast as the sea.

Midnight lullabies and sunlit delight,
Stories whispered beneath the soft night.
Dreams we cradled, hopes we spun,
A journey begun with the rise of the sun.

Faces once small, now growing bold,
Yet love stays constant, steady, untold.
Through every tear, each joyful cheer,
We hold these pages—love sincere.

So turn each picture, let time embrace,
A decade of joy we’ll never replace."
      type="string" />

  <StartFolder 
      value=".\1982 to 1991 -- A New Generation of Blocks\1982"
      type="string" />

  <EndFolder 
      value=".\1982 to 1991 -- A New Generation of Blocks\1991"
      type="string" />

  <Query value="" type="string" />

  <ExportFolder value=".\Books\" type="string" />

  <ExportPages value="" type="string" />

  <ExportDPI value="400" type="string" />

</PhotoPrinter>

The user does not see the underlying XML, but fills in this information in a property panel:

<img width="771" height="584" alt="image" src="https://github.com/user-attachments/assets/b608a981-4c43-4938-9ab8-65c148ea22d5" />

After the book is created, there are multiple methods of exporting the book:

* Printing to a printer or PDF print driver.
* Exporting page images and letting scanner software create a PDF.
* Having Photo Printer export a PDF file directly.

The books follow Kindle rules with mirrored margins and are limited to letter size pages (8 1/2 x 11 inches).

<img width="2975" height="3850" alt="page_011" src="https://github.com/user-attachments/assets/25505204-2e6b-4baa-a8e6-43f4f391da3a" />


