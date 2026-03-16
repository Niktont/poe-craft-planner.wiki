Plan consist of steps, steps have name, description, resources and results. Steps description can render Markdown/HTML and local images. Description can be edited by clicking on it and pressing F2 or from context menu.

Resources and results contain items of types Exchange, Trade, Custom and Step. Exchange type is for items which can be traded on currency exchange, Trade type - for other items, for Custom items you can specify cost in currency, gold and time yourself, Step items refers to previous steps of the plan. Check header tooltip for descriptions of columns. Link can be opened with CTRL+click. Items can be moved in and between resources and results by dragging.

<img width="808" height="674" alt="image" src="https://github.com/user-attachments/assets/ef20bebf-544b-4ae0-847f-161327c84f20" />

Steps can be duplicated or copied and pasted from the context menu. Copy will take only reference to the step, so don't delete it before pasting. Pasting step will also paste all of its dependencies (Step items in resources and results).

Checkbox in the top right corner of steps used to set Final step for the plan. If you uncheck it, last step in the plan will be considered as Final. Costs of Final step will be displayed in the title of plan and in dock windows.

Items can be added or deleted with actions in the context menu:

<img width="342" height="314" alt="image" src="https://github.com/user-attachments/assets/e3b8b01c-31e3-47d2-adda-f172bc403c19" />

Confirmation for deleting search can be skipped by holding SHIFT while clicking. You can set time of the item as default for specific search (Trade items) or currency (Exchange items).
