# Table of Contents

* [The Global Idea](#the-global-idea)
* [The VCEditor Collation Workspace](#the-vceditor-collation-workspace)
* [Making a Selection](#making-a-selection)
* [Adding and Deleting Quires and Subquires](#adding-and-deleting-quires-and-subquires)
* [Adding and Deleting Leaves](#adding-and-deleting-leaves)
* [Conjoins](#conjoins)
* [Generating Folio or Page Numbers](#generating-folio-or-page-numbers)
* [Editing Attributes](#editing-attributes)
* [Sewing and Tacketing](#sewing-and-tacketing)
* [Tabulating Leaf Attributes](#tabulating-leaf-attributes)
* [Filtering](#filtering)

# The Global Idea

VCEditor models the collation structure of a manuscript by decomposing it into the following entities:

* _Group:_ Any ordered set of leaves and/or subgroups bound in a cohesive unit. This can represent quires, chapters, sections, etc.
* _Leaf:_ One single sheet of writing material extending outwards from the bound spine, with a recto side (upper) and a verso side (lower). Note that the VisColl Data Model treats a bifolium as two leaves associated with each other via a special "conjoined to" relationship.
* _Side:_ One side of a leaf. Can be recto (upper) or verso (lower).
* _Term:_ A reusable tag with a title and description that can be applied to any number of groups, leaves and/or sides. Terms are organized into taxonomies. Taxonomies and terms can be configured in the TAXONOMIES tag on the left.

Once a collation is built, VCEditor can export it in several formats: JSON, VisColl XML, a full diagram in PNG, SVG (individual files for each quire), a text file with collation formulas [although this isn't working at the moment], or HTML for presenting on a website.

[![The Global Idea](https://yt-embed.herokuapp.com/embed?v=jlC5BpN8RE0)](https://www.youtube.com/watch?v=jlC5BpN8RE0 "The Global Idea")

# The VCEditor Collation Workspace

The VCEditor collation workspace features three visualization modes.

## Visual Mode

This mode allows you to build your collation on a visual map.

[[/images/viscoll-collations-mode-01.png]]

1.  The interactive visual map.
2.  An active selected leaf or side of the leaf.
3.  Editable properties of the selected leaf or side of the leaf.
4.  Actions applicable to the leaf or side of the leaf (adding groups/leaves next to the leaf, delete the leaf)

## Tabular Mode

This mode allows you to build your collation on an item-by-item basis.

[[/images/viscoll-collations-mode-02.png]]

1.  The interactive visual map.
2.  An active selected leaf.
3.  Editable properties of the selected leaf.
4.  Actions applicable to the leaf (adding groups/leaves next to the leaf, delete the leaf)

## Viewing Mode

This mode is a read-only preview of the resulting collation.

[[/images/viscoll-collations-mode-03.png]]

You can toggle the image viewer to view the recto and verso sides of a selected leaf simultaneously.

[[/images/viscoll-collations-mode-04.png]]

[![The Collation Workspace](https://yt-embed.herokuapp.com/embed?v=Ygw3md3UBj4)](https://www.youtube.com/watch?v=Ygw3md3UBj4 "The Collation Workspace")

# Making a Selection

To select a group or leaf, simply click on it. Clicking again deselects it.

To select multiple groups or leaves (type cannot be mixed), you can do one of the following:

* By holding down Shift while clicking on two groups/leaves that are not consecutive. This will select all groups/leaves in the range, including the ones that are selected.
* By holding down Ctrl while clicking on multiple groups/leaves/sides, which may or may not be consecutive. This will select all the groups/leaves/sides you clicked on.
* By selecting an option under "Selector" in the side menu. This will select all entities in the project specified by the option you chose.

[![Making a Selection](https://yt-embed.herokuapp.com/embed?v=LLYxaSKcLeY)](https://www.youtube.com/watch?v=LLYxaSKcLeY "Making a Selection")

# Adding and Deleting Quires and Subquires

To add a new quire to an empty project, select "Add New Group" in Visual or Tabular Mode.

[[/images/viscoll-add-group-00.png]]

To add a new quire to an existing project, select a quire and click "Add", then specify whether you would like to add a new quire above or below the selected quire.

[[/images/viscoll-add-group-01.png]]

[[/images/viscoll-add-group-02.png]]

In either case, you can specify how many quires to insert, and optionally how many leaves are in each and whether they are conjoined. Finish by selecting "Submit".

[[/images/viscoll-add-group-03.png]]

To add a subquire (that is, a quire nested inside another quire), select the parent quire and click "Add", then specify you would like to add a new quire inside the selected quire.

[[/images/viscoll-add-group-04.png]]

Specify how many leaves are in the quire and whether it is conjoined. Finish by selecting "Submit".

[[/images/viscoll-add-group-05.png]]

To delete a quire or a subquire, select it and click "Delete". If you delete a quire that contains a subquire, the entire quire, including the subquire, will be deleted. 

[[/images/viscoll-delete-group-01.png]]

[![Adding Quires to an Existing project](https://yt-embed.herokuapp.com/embed?v=5tGEVx_yKwA)](https://www.youtube.com/watch?v=5tGEVx_yKwA "Adding Quires to an Existing project")
[![Adding Quires to an Empty Project](https://yt-embed.herokuapp.com/embed?v=BGlY1jht3eY)](https://www.youtube.com/watch?v=BGlY1jht3eY "Adding Quires to an Empty Project")
[![Adding Subquires](https://yt-embed.herokuapp.com/embed?v=Z54eD2KGlJQ)](https://www.youtube.com/watch?v=Z54eD2KGlJQ "Adding Subquires")
[![Deleting Quires](https://yt-embed.herokuapp.com/embed?v=EMUnEvG9-4M)](https://www.youtube.com/watch?v=EMUnEvG9-4M "Deleting Quires")

# Adding and Deleting Leaves

To add leaves inside a quire, select a leaf in Visual or Tabular Mode, then select "Add".

[[/images/viscoll-add-leaf-04.png]]

Specify whether to add the new leaves above or below the selected leaf, then indicate the number of leaves to insert and whether they are conjoined, then select "Submit".

[[/images/viscoll-add-leaf-05.png]]

To add new leaves at the front of a quire, select a quire in Visual or Tabular Mode, then select "Add" > "Add Leaf(s) Inside".

[[/images/viscoll-add-leaf-01.png]]

Specify the number of leaves to insert and whether they are conjoined, then select "Submit".

[[/images/viscoll-add-leaf-02.png]]

[[/images/viscoll-add-leaf-03.png]]

When you use the "Add Leaf(s) Inside" function, leaves are always added at the top of a quire and are part of the main quire. Groups of leaves added inside a quire are also considered to be part of that quire. Subquires are distinct and have their own number (i.e., the first subquire in quire 2 will be numbered 2.1) and can be selected separately from the parent quire. 

If you want to add leaves and then incorporate them into the quire, you will have to redo the conjoins (see the next section).

To delete a leaf, highlight the leaf, and then click "Delete". You can also select multiple leaves for deletion, either by selecting a range of leaves using the Shift key, or by holding down Ctrl while clicking on multiple leaves to select the leaves you clicked on, whether they are consecutive or not. Click "Delete" to delete all the selected leaves.

[![Adding and Deleting Leaves](https://yt-embed.herokuapp.com/embed?v=6Q-MJHQpjMg)](https://www.youtube.com/watch?v=6Q-MJHQpjMg "Adding and Deleting Leaves")

# Conjoins

Conjoins describe the contiguous attachment of pages within a quire. By default, conjoined leaves form a series of nested "U" shapes when viewed from the side. In the example below, Quire 1 contains 4 conjoined leaves and Quire 2 contains 4 unconjoined leaves.

[[/images/viscoll-conjoins-01.png]]

To conjoin a series of unconjoined leaves, select them in Visual or Tabular Mode, then click "Conjoin Selected Leaves". Note that if there is an odd number of selected leaves, the middle leaf will be left unconjoined. You can also recalculate collation in a quire if you have added unconjoined leaves. Select all of the leaves in the quire (not the quire, but the leaves) and then click "Conjoin Leaves." It will recollate the whole quire. If there is an odd leaf it will be placed in the middle of the quire..

[[/images/viscoll-conjoins-02.png]]

[[/images/viscoll-conjoins-03.png]]

To remove a leaf from a conjoin, select it in Visual or Tabular mode, then set its "Conjoined To" attribute back to None. Note that this will also release the other attached leaf from the conjoin.

[[/images/viscoll-conjoins-04.png]]

[[/images/viscoll-conjoins-05.png]]

[![Conjoins](https://yt-embed.herokuapp.com/embed?v=lijMZNCHZVI)](https://www.youtube.com/watch?v=lijMZNCHZVI "Conjoins")

# Generating Folio or Page Numbers

To generate folio or page numbers, select multiple leaves, then select the "Generate Folio/Page Numbers" button.  

[[/images/generate_folio-page_01.png]]

Select "Folio numbers" or "Page numbers", then specify the value that you want to start the folio/page numbers with and then select "Submit".

[[/images/generate_folio-page_02.png]]

[[/images/generate_folio-page_03.png]]

You can also renumber leaves, for example if you have added leaves or subquires. The process is the same: select all the leaves you want to renumber (you can renumber the entire manuscript, or only start with the unnumbered leaves and renumber to the end), then select the "Generate Folio/Page Numbers" button.

[[/images/generate_folio-page_04.png]]

Select "Folio numbers" or "Page numbers", then specify the value that you want to start the folio/page numbers with and then select "Submit".

[[/images/generate_folio-page_05.png]]

[[/images/generate_folio-page_06.png]]

You can also edit individual folio or page numbers as attributes, see the next section.

[![Generating Folio or Page Numbers](https://yt-embed.herokuapp.com/embed?v=ukJR-oVw0hc)](https://www.youtube.com/watch?v=ukJR-oVw0hc "Generating Folio or Page Numbers")

# Editing Attributes

To edit attributes, select a group, leaf or side, then simply select new values for attributes on the attributes you wish to change. Your changes will be saved automatically.

[[/images/viscoll-edit-attributes-01.png]]

To edit attributes in bulk, select two or more groups, leaves or sides (type cannot be mixed). Tick the checkboxes beside the attribute(s) that you wish to change, then select a new value for each. Click "Submit Changes" to finish.

[[/images/viscoll-edit-attributes-01a.png]]

[![Editing Attributes](https://yt-embed.herokuapp.com/embed?v=bC8W30dUFQg)](https://www.youtube.com/watch?v=bC8W30dUFQg "Editing Attributes")

## Sewing and Tacketing

Sewing and tacketing are special attributes applied to conjoined leaves within a group. You can apply these using Visual Mode or Tabular Mode.

### In Visual Mode

Select a quire or subquire (you have to select the entire quire to do it, not leaves), then click the + button for sewing or tacketing.

[[/images/viscoll-edit-attributes-02.png]]

Drag a line across the conjoins to sew or tacket.

[[/images/viscoll-edit-attributes-03.png]]

[[/images/viscoll-edit-attributes-04.png]]

You can draw the sewing line anywhere on a quire, and the line need not pass through all of the bifolia.

[[/images/viscoll-edit-attributes-09.png]]

[[/images/viscoll-edit-attributes-10.png]]

### In Tabular Mode

Select a group of conjoined leaves, then click the + button for sewing or tacketing.

[[/images/viscoll-edit-attributes-05.png]]

Specify the starting and ending leaves, then click "Submit".

[[/images/viscoll-edit-attributes-06.png]]

[[/images/viscoll-edit-attributes-07.png]]

[[/images/viscoll-edit-attributes-08.png]]

[![Sewing and Tacketing](https://yt-embed.herokuapp.com/embed?v=H295Ci4esYs)](https://www.youtube.com/watch?v=H295Ci4esYs "Sewing and Tacketing")

# Tabulating Leaf Attributes

In Tabular Mode, you can view leaf properties in table form. Select any leaf, then click on the eye icon next to an attribute to toggle it. Its value across all leaves will be shown as a column in the table.

[[/images/viscoll-tabulate-attributes-01.png]]

To hide the attribute column again, click on the eye icon again.

[![Tabulating Leaf Attributes](https://yt-embed.herokuapp.com/embed?v=VxpB-DEqeio)](https://www.youtube.com/watch?v=VxpB-DEqeio "Tabulating Leaf Attributes")

# Filtering

**Please note that as of November 23, 2021, the Filtering system may not work as expected. Specifically, the Term filtering, once engaged, filters the terms themselves, not the quires, leaves, or sides that the terms are attached to. So a search for Term = illustration and Term = Section Two, rather than filtering in all leaves from Section Two that have illustrations on them, will instead filter nothing. We are aware of this issue and we will be working on it. In the meantime, please be aware of the issue.**

In all three modes, you can use the attribute filter to quickly find highlight and select groups, leaves, sides and/or terms.

To toggle the attribute filter, click on the filter icon on the top bar.

[[/images/viscoll-filter-01.png]]

The following search form will appear:

[[/images/viscoll-filter-02.png]]

* _Type:_ The type of entity to find. This can be Group, Leaf, Side or Term.
* _Attribute:_ The attribute to filter by.
* _Condition:_ The operator to use to compare with the given value. This can be "equals", "not equals", "contains" or "not contains", depending on the attribute.
* _Value:_ The value to search by.
* _Conjunction:_ If you have multiple filter conditions, you can choose AND to find only entities fitting all the conditions you specified, or OR to find entities that fit any of the conditions.

As soon as you complete your first filtering condition, the view will automatically start highlighting all matches. From there, you can:

* Click + to include additional filtering conditions. You will be required to specify AND or OR to relate the new condition with existing one(s).
* Click the "Select..." dropdown to select or deselect the matched entities. This allows you to edit their attributes or delete them.

[[/images/viscoll-filter-03.png]]

Once you are done with the filter and wish to return to a normal view, click "Clear Filter" to reset the conditions, then click on the filter icon.

[[/images/viscoll-filter-04.png]]
