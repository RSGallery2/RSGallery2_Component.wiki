Test:

Here may be parts and pieces of the (to be created) documentation



***
## New Gallery:
On save the date , user oid and ... are added to the data.
The ordering is set to "1" so the latest entry has the lowest order number and appears as first entry in lists


***
Permissions (J3.x)

# Permissions / ACL
## 1) Permissions for frontend "mygallery"

Added more permissions for the Site Administrator to set to allow frontend users in My Galleries to delete images/galleries they own, edit the state of images/galleries they own and create images/galleries in galleries they own. Descriptions of these new permissions:

    Create Own: Set at component and gallery level. This allows the user to upload images to galleries that he owns and create galleries in parent galleries that he owns. The "create own" permission allows to create (sub)galleries and upload images for any gallery that the user has this permission for where the user is the owner of the gallery.
    Delete Own: Set at component, gallery and item level. This allows the user to delete images or galleries that he owns.
    Edit State Own: Set at component, gallery and item level. This allows the user to edit the state (published or not) of images or galleries that he owns.
    Create: (Joomla) permission allows to create (sub)galleries and upload images for any gallery that the user has this permission for. 

Basically, "Create own", "Delete own" and "Edit state own" are implemented the same way as the "... Own" permission that is in the Joomla Core. So if you understand Joomla's core permissions, and the distinction between Edit and Edit Own, then you'll understand this as well. 

Note that these permissions are not implemented in the backend, users logged in via the backend need Create permission, Delete permission or Edit State permission.

 
## 2) General permission definitions
### 2. 1) General actions for com_rsgallery2 component

(==> Options button in control panel or input in 'system configuration' -> row RSGallery2 -> register permissions)

Available permissions

    core.admin JACTION_ADMIN: JACTION_ADMIN_COMPONENT_DESC
    core.manage JACTION_MANAGE: JACTION_MANAGE_COMPONENT_DESC
    core.create JACTION_CREATE: JACTION_CREATE_COMPONENT_DESC
    rsgallery2.create.own COM_RSGALLERY2_ACCESS_COMPONENT_CREATE_OWN: COM_RSGALLERY2_ACCESS_COMPONENT_CREATE_OWN_DESC
    core.delete JACTION_DELETE: JACTION_DELETE_COMPONENT_DESC
    rsgallery2.delete.own COM_RSGALLERY2_ACCESS_COMPONENT_DELETE_OWN: COM_RSGALLERY2_ACCESS_COMPONENT_DELETE_OWN_DESC
    core.edit JACTION_EDIT: JACTION_EDIT_COMPONENT_DESC
    core.edit.own JACTION_EDITOWN: JACTION_EDITOWN_COMPONENT_DESC
    core.edit.state JACTION_EDITSTATE: JACTION_EDITSTATE_COMPONENT_DESC
    rsgallery2.edit.state.own COM_RSGALLERY2_ACCESS_COMPONENT_EDIT_STATE_OWN: COM_RSGALLERY2_ACCESS_COMPONENT_EDIT_STATE_OWN_DESC 

RSGallery2 specific actions for the component

    rsgallery2.vote COM_RSGALLERY2_ACCESS_COMPONENT_VOTE: COM_RSGALLERY2_ACCESS_COMPONENT_VOTE_DESC
    rsgallery2.comment COM_RSGALLERY2_ACCESS_COMPONENT_COMMENT: COM_RSGALLERY2_ACCESS_COMPONENT_COMMENT_DESC 

### 2. 2) Permissions for galleries

(==> Permissions at bottom of edit gallery screen)

Available permissions

    core.create JACTION_CREATE: COM_RSGALLERY2_ACCESS_GALLERY_CREATE_DESC
    rsgallery2.create.own COM_RSGALLERY2_ACCESS_GALLERY_CREATE_OWN: COM_RSGALLERY2_ACCESS_GALLERY_CREATE_OWN_DESC
    core.delete JACTION_DELETE: COM_RSGALLERY2_ACCESS_GALLERY_DELETE_DESC
    rsgallery2.delete.own COM_RSGALLERY2_ACCESS_GALLERY_DELETE_OWN: COM_RSGALLERY2_ACCESS_GALLERY_DELETE_OWN_DESC
    core.edit JACTION_EDIT: COM_RSGALLERY2_ACCESS_GALLERY_EDIT_DESC
    core.edit.own JACTION_EDITOWN: COM_RSGALLERY2_ACCESS_GALLERY_EDITOWN_DESC
    core.edit.state JACTION_EDITSTATE: COM_RSGALLERY2_ACCESS_GALLERY_EDITSTATE_DESC
    rsgallery2.edit.state.own COM_RSGALLERY2_ACCESS_GALLERY_EDIT_STATE_OWN: COM_RSGALLERY2_ACCESS_GALLERY_EDIT_STATE_OWN_DESC 

RSGallery2 specific actions for galleries

    rsgallery2.vote COM_RSGALLERY2_ACCESS_GALLERY_VOTE: COM_RSGALLERY2_ACCESS_GALLERY_VOTE_DESC
    rsgallery2.comment COM_RSGALLERY2_ACCESS_GALLERY_COMMENT: COM_RSGALLERY2_ACCESS_GALLERY_COMMENT_DESC  

## 3) Permissions for images

(==> Permissions at bottom of edit images screen)

Available permissions

    core.delete JACTION_DELETE: New setting for delete actions for this item and the calculated setting based on the parent gallery and group permissions."
    rsgallery2.delete.own "Delete Own": "New setting for delete own actions for this item and the calculated setting based on the parent gallery and group permissions."
    core.edit JACTION_EDIT: New setting for edit actions for this item and the calculated setting based on the parent gallery and group permissions.
    core.edit.own JACTION_EDITOWN: "New setting for edit own actions for this item and the calculated setting based on the parent gallery and group permissions." <jaction_editown: com_rsgallery2_access_item_editown_desc="" li="">
    core.edit.state JACTION_EDITSTATE: New setting for edit state actions for this item and the calculated setting based on the parent gallery and group permissions.
    rsgallery2.edit.state.own "Edit State Own": "Edit State Own"_DESC 


