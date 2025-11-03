# Permissions

To add a permission check for your add-on logs, follow these steps:

1. In your Admin Control Panel, go to: Development → Administrator permissions → Add admin permission
2. Fill in the details as follows:
   - Permission ID: `sylLib_vendor_addon`
     - If you can't fit your entire add-on id, type as much as you can. For example, if your add-on id is `Addon/LongExampleAddonId`, you might use `sylLib_addon_longexamp`.
   - Title: `Vendor/Addon - addon logs`
   - Display order: `15050+` (or any value you prefer; just ensure it's higher than `15050` so it appears below the main Sylphian Library permission)
   - Add-on: `Vendor/Addon` (your add-on id)
3. Save the permission.

Now only administrators with that permission will be able to view your add-on logs.