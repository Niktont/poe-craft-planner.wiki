Plan consist of steps, steps have name, description, resources and results. Steps description can render Markdown/HTML and local images. Description can be edited by clicking on it and pressing <kbd>F2</kbd> or from context menu. Plans can be opened in a new window with middle mouse button.

Resources and results contain items of types Exchange, Trade, Custom, Step and Plan. Exchange type is for items which can be traded on currency exchange, Trade type - for other items, for Custom items you can specify cost in currency, gold and time yourself, Step items refers to previous steps of the plan, Plan items refers to other plans. Check header tooltip for descriptions of columns.

Num and Time columns can be set with arithmetic expression, supported operators: "+", "-", "*", "/", "^" - power, "(" and ")".

Link can be opened with <kbd>Alt</kbd>+Click. Items can be moved in and between resources and results by dragging. Plans and folders from dock windows can also be dropped into item tables or into description, hold <kbd>Alt</kbd> while starting drag to not switch current plan.

<img width="827" height="582" alt="image" src="https://github.com/user-attachments/assets/7f083993-936e-4e89-b5d1-e12e096e202f" />

Steps can be duplicated or copied and pasted from the context menu. Copy will take only reference to the step, so don't delete it before pasting. Pasting step will also paste all of its dependencies (Step items in resources and results).

Checkbox on the right of title of steps is used to set Final step for the plan. If you uncheck it, last step in the plan will be considered as Final. Costs of Final step will be displayed in the title of plan and in dock windows.

Items can be managed with actions in the context menu:

<img width="246" height="263" alt="image" src="https://github.com/user-attachments/assets/1a949ba1-9bc5-4215-8f29-6f92dcd29b12" />
<img width="246" height="232" alt="image" src="https://github.com/user-attachments/assets/2806cc99-151c-4085-b769-8b9970e5c1ba" />

Confirmation for search deleting can be skipped by holding <kbd>SHIFT</kbd> while clicking. You can set time of the item as default for specific search (Trade items) or currency (Exchange items).

## Custom cost calculation

You can set custom expression for calculating total cost of resources and results. In expression integers refers to items row number, following operations are supported:
- Addition with operator "+".
- Subtraction with operator "-".
- Minimum with operator "|" or function "min".
- Maximum with operator "&" or function "max".
- Parenthesized expressions.

<img width="445" height="163" alt="image" src="https://github.com/user-attachments/assets/bc82df56-3359-42ef-9c0d-7ebcfdb9d577" />

Operators "|" and "&" have higher precedence than "+" and "-".