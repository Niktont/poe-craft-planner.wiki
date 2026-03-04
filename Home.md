# Home

## Initialization

On the first startup you need to select leagues and app will initialize currency data, this should take around two and a half minutes. Later you can change leagues or reinitialize data in the Settings.

## UI
### Main UI

<img width="780" height="500" alt="image" src="https://github.com/user-attachments/assets/c65e42fa-69ca-467a-9180-a30e3c6accd0" />

1. You can manage Plans and Folders from context menu, they can be renamed by double clicking and moved by dragging.
2. New Steps can be added to the current plan by using Add Step in the toolbar, they can also be duplicated from context menu. You can use Markdown/HTML in description, start and finish editing it from its context menu. Descriptions can be hidden/shown with ALT+D or from View menu.
3. Items can be managed from context menu, they can also be moved by dragging, you can see columns description in the tooltip of theirs header.

### Manage Searches

You can add trade searches in the Manage Searches dialog, which can be opened from the toolbar or from Edit menu:

<img width="552" height="232" alt="image" src="https://github.com/user-attachments/assets/e32f8f0e-31dc-4c5f-b9fc-aa55dbf71839" />

Query can be filled in two ways:

1. Open Dev Tools (F12) in your browser, load search url and select request with league name in the Network tab, copy Payload object and paste it in the Query field (for Google Chrome, should be similiar in different browsers):

    <img width="518" height="406" alt="image" src="https://github.com/user-attachments/assets/a1fe7e35-ce6c-4252-9d99-3870abe8be1a" />

2. If you log in on PoE website in-app browser, it will be used for loading query with "Load query" button.

After saving, searches can be selected in the Link column for Trade Items.

### Update Costs

You can update costs for current plan by using Update Costs in the toolbar, this will update outdated costs and recalculate totals for its steps.

### Menus

Plans can be saved and imported in the File menu, searches can be added for specific game from Edit menu, in-app browser page can be opened from View menu. Leagues and parameters for requests to trade website and poe.ninja can be changed in the Settings dialog.

