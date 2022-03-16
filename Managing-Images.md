# Table of Contents

* [The Image Manager](#the-image-manager)
  * [Uploading Images](#uploading-images)
  * [Importing Images from IIIF (International Image Interoperability Framework)](#importing-images-from-iiif-international-image-interoperability-framework)
* [Linking Images](#linking-images)
* [Unlinking Images](#unlinking-images)
* [Viewing Linked Images](#viewing-linked-images)
* [The Image Collections Manager](#the-image-collections-manager)

There are two places to manage images in VCEditor: The Image Manager and the Image Collections Manager. An Image Manager is available in each Collation project to manage images for that project, while the Image Collections Manager is an umbrella manager over images for all Collation projects.

# The Image Manager

You can add images to your project to build interactive virtual previews. These images can be uploaded and accessed from the Image Manager. When you are logged into a project, select "Images" from the side menu, then switch to the "Manage Images" tab from the top bar.

[[/images/viscoll-image-manager.png]]

[![The Image Manager](https://yt-embed.herokuapp.com/embed?v=cBcP6C0bA4M)](https://www.youtube.com/watch?v=cBcP6C0bA4M "The Image Manager")

## Uploading Images

To upload your own images, use the file selector under "Upload images" to choose image files from your system, then click "Upload" to continue.

[[/images/viscoll-upload-images-01.png]]

Your images will appear as a collection named "Uploaded Images".

[[/images/viscoll-upload-images-02.png]]

[![Uploading Images](https://yt-embed.herokuapp.com/embed?v=sfFPJo2ZUFw)](https://www.youtube.com/watch?v=sfFPJo2ZUFw "Uploading Images")

## Importing Images from IIIF (International Image Interoperability Framework)

In addition to uploading your own images, you can also fetch scalable images referenced by IIIF manifest files. Simply enter the manifest's URL, then click "Add" to continue. VCEditor requires securely served manifests (ones where the URL begins with https) - if you have trouble uploading a IIIF manifest and it begins with http only, try adding an "s" at the end.

[[/images/viscoll-upload-images-03.png]]

Your images will appear as a collection with the same name as the label on the manifest. You can change a collection name by clicking on the name and typing in a new one.

[[/images/viscoll-upload-images-04.png]]

[![Importing Images from IIIF](https://yt-embed.herokuapp.com/embed?v=ranAgYG96wo)](https://www.youtube.com/watch?v=ranAgYG96wo "Importing Images from IIIF")

# Linking Images

Images can be linked to sides to build a virtual preview of the collated manuscript. To link an image, select "Images" from the side menu and switch to the "Map Images" tab. You will see the following mapping form:

[[/images/viscoll-upload-images-05.png]]

Use the "Move to Mapping" buttons (+) to send sides and their corresponding images to the mapping area, in order of appearance.

[[/images/viscoll-upload-images-05a.png]]

You can also hold down Shift while clicking to select a range of sides or images, or Ctrl to select multiple individual sides or images. Selected ranges can be sent to the mapping in batch by clicking the "Move to Mapping" button.

[[/images/viscoll-upload-images-05b.png]]

To add images from IIIF manifests, click on "Uploaded Images" to access a drop-down and select the IIIF manifest. Map as above.

[[/images/viscoll-upload-images-05c.png]]

When you are done mapping, there must be an equal number of matched sides and images. Here is an example of a valid mapping:

[[/images/viscoll-upload-images-06.png]]

To apply your mapping, click "Submit Mapping" to start pairing the sides with images.

[![Linking Images](https://yt-embed.herokuapp.com/embed?v=XHmAkkYryfo)](https://www.youtube.com/watch?v=XHmAkkYryfo "Linking Images")

![](https://youtu.be/S2j45SaGnfo)

# Unlinking Images

To unlink an image, select "Images" from the side menu and switch to the "Map Images" tab. Click the - button on each pairing that you wish to unlink.

[[/images/viscoll-unlink-images-01.png]]

You can also hold down Shift while clicking to select a range of sides or images, or Ctrl to select multiple individual sides or images. Selected ranges can be removed from the mapping in batch by clicking the "Move to Backlog" button.

[[/images/viscoll-unlink-images-02.png]]

To apply your changes, click "Submit Mapping" to confirm.

[![Unlinking Images](https://yt-embed.herokuapp.com/embed?v=PMWs-77FvQA)](https://www.youtube.com/watch?v=PMWs-77FvQA "Unlinking Images")

# Viewing Linked Images

## In Visual and Tabular Mode

When you select a leaf with images linked to any of its sides, the linked images of the recto and verso appear in the leaf's properties box as thumbnails.

[[/images/viscoll-view-images-01.png]]

Clicking the thumbnails allows you to view the images in greater detail using the OpenSeadragon zoomable viewer.

[[/images/viscoll-view-images-02.png]]

As of March 2022, you can also view conjoined leaves using Bifolia View. When you select a leaf that has a conjoin with images linked to any of its sides, you will have the option to view INNER BIFOLIA or OUTER BIFOLIA. This option will not be available for single leaves or for leaves without images mapped to them.

![](https://64.media.tumblr.com/3c275075791a81c4e06fccf6b755c9e4/74204ed69b98f1ef-7d/s1280x1920/8f8d19d5f798785573fcfb69a1df1dd4eac040e5.pnj)

Clicking on these will open an image view with the page image alongside the image of the conjoined page. INNER BIFOLIA will display the side of the bifolia that faces inside the quire (i.e., the verso of the smaller-numbered leaf on the left and the recto of the larger-numbered leaf on the right), and OUTER BIFOLIA will display the side of the bifolio that faces the outside of the quire (i.e., the verso of the larger-numbered leaf on the left and the recto of the smaller-numbered leaf on the right).

![](https://64.media.tumblr.com/10ad2be34938507355bfeee203249a9e/74204ed69b98f1ef-eb/s1280x1920/f64713ce54ce88ac197e88b83a4e1be6c725d027.pnj)

The same buttons appear in the Viewing Mode and Tabular Mode.

[![Bifolia View](https://yt-embed.herokuapp.com/embed?v=S2j45SaGnfo)](https://www.youtube.com/watch?v=S2j45SaGnfo "Bifolia View")

## In Viewing Mode

In Viewing Mode, select "Image Viewer" to show the OpenSeadragon zoomable viewer. Click on any leaf to view the images linked to the two sides of the selected leaf.

[[/images/viscoll-view-images-03.png]]

[![Viewing Linked Images](https://yt-embed.herokuapp.com/embed?v=fFOaYXaNE14)](https://www.youtube.com/watch?v=fFOaYXaNE14 "Viewing Linked Images")

# The Image Collections Manager

When you are logged into VCEditor and on the main page, select Image Collections in the side menu. All images in all collections will automatically display.

[[/images/viscoll-view-image-collections-01.png]]

Click on Show All Images to select images to view. You can select Show orphaned images (image files that aren't attached to a Collation project) or images for any project. 

[[/images/viscoll-view-image-collections-02.png]]

Images and image collections can be shared between projects. First, select the images. Then click on the line above Delete to access the list of projects. Click on one to share images. The new collection will appear as buttons under Projects in Common.

[[/images/viscoll-view-image-collections-03.png]]

To remove images from a collation, click the x on the collation project's button.

[[/images/viscoll-view-image-collections-04.png]]

To unselect all checked images, click Clear Selection.

[[/images/viscoll-unselect-images-01.png]]

To bulk delete images, select the image files to delete and click Delete.

[[/images/viscoll-bulk-delete-images-01.png]]

To upload images in the Image Collections Manager, first click on Show All Images to bring up the Upload images section in the right side menu, then upload images by browsing your computer. (Upload IIIF manifests in the collation-specific Image Manager only)

[[/images/viscoll-upload-image-collections-01.png]]

New images are added at the bottom of the list of images, scroll all the way down to find them or select Show orphaned images from the drop-down. Assign uploaded images to collation projects as described above.

[[/images/viscoll-upload-image-collections-02.png]]

[![The Image Collections Manager](https://yt-embed.herokuapp.com/embed?v=AAZ3RFTsOO0)](https://www.youtube.com/watch?v=AAZ3RFTsOO0 "The Image Collections Manager")