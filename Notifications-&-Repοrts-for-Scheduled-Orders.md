## Notification for Scheduled Orders
A systemic notification for Successfully Executed 'Scheduled Orders' called Scheduled Order Execution Successfully Completed is introduced, which informs the end customer that their Scheduled Order has been successfully executed.
### Scheduled Order Execution Successfully Completed:
* This notification is sent to the predefined Primary Contact to inform them that their Scheduled Order has been successfully executed.
* When the status of a Scheduled Order changes from "Scheduled" to "Executed," the notification is dispatched.
* Visual Confirmation: The notification provides a clear and concise update, complete with a screenshot for reference, ensuring you have all the details you need.
### Scheduled Order Execution Failed:
* This notification alerts the predefined Primary Contact that their Scheduled Order has failed during execution.
* It is sent when the status of a Scheduled Order remains "Scheduled" due to an error preventing its completion.
* Error Details: The notification includes a screenshot and information about the failure, helping you understand what went wrong and take necessary 
  action.
## Merge Field for Scheduled Orders in Reports & Notifications
The Order Schedule Effective Date merge field is designed to give you clear visibility into the status and scheduling of your orders, enhancing your ability to manage them effectively.
The Order Schedule Effective Date is a merge field—{#Orders.OrderScheduleEffectiveDate#}—that shows the effective date when a scheduled order is set to be executed. 
* **Scheduled Orders**: When an order is in the “scheduled” status, the merge field displays the effective date for its execution. This allows you to see which orders are scheduled and when they are expected to be processed.
* **Executed or Failed Orders**: If an order has already been executed or failed to execute, the field value will be “null”. This helps you quickly identify which orders are still pending and which ones have been completed or encountered issues.
