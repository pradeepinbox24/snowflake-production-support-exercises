Exercise 1: Production Incident – Daily Sales Report Showing Previous Day's Data

  1. If I receive a complaint at 6 AM that the daily sales report is showing yesterday's numbers, my first priority would be to understand the impact and identify where the data pipeline got delayed.
  2.First, I would acknowledge the issue to the business partner and inform them that I am checking the data pipeline. From the technical side, I would start by checking the Snowflake query history to see whether the queries executed successfully or failed. Then I would check the task history to verify whether all tasks in the chain completed successfully and whether any task was delayed or skipped.
  3.Next, I would check the Snowpipe status to confirm whether the latest files arrived and were loaded into the staging table. I would also check the stream status to see whether any unprocessed changes are pending.
  4. Once I identify the issue, such as a missing file, delayed Snowpipe load, or failed task, I would take the necessary action based on the root cause. After the data is processed, I would validate the latest business date and row counts before asking the business team to verify the report.
  5. For ticket updates, I would document the initial issue, investigation details, root cause, action taken, and validation results. After business confirmation, I would close the incident.
  6.For a permanent fix, I would raise a change request, document the root cause and proposed solution, test it in lower environments, get the required approvals, and then deploy it through the approved release process.

Exercise 2: SQL – Identify Duplicates and Load the Latest Order Record

If the same order arrives multiple times with different load timestamps, I would use ROW_NUMBER() to identify duplicates and select only the latest record.

1.To Find duplicate orders:

Select order_id, count (*) as duplicate_count
From staging_orders
Group by order_id having count(*) > 1;

2. To load only the latest record using MERGE:

Merge into target_orders T
Using (Select * From staging_orders Qualify Row_number() over (Partition by order_id  Order by load_time desc ) = 1) S ON T.order_id = S.order_id
When matched then 
    Update set
        T.customer_id = S.customer_id,
        T.order_amount = S.order_amount,
        T.order_status = S.order_status,
        T.load_time = S.load_time

When not matched then
    Insert (
        order_id,
        customer_id,
        order_amount,
        order_status,
        load_time
    )
    Values(
        S.order_id,
        S.customer_id,
        S.order_amount,
        S.order_status,
        S.load_time
    );
     After the MERGE, I would validate the data by comparing the distinct order count in the staging table with the target table count for the same batch.
     I would also check whether any duplicate order IDs exist in the target table and verify that the latest load timestamp is available for each order.If there is any mismatch, I would investigate it before confirming the load as successful.

Exercise 3: Controlled Change – Fixing a Discount Calculation Bug in Production

  1. Since this is a production change in a SOX-compliant environment, I would not directly modify the stored procedure in production.
  2. First, I would understand the issue and reproduce the incorrect discount calculation using sample data. I would discuss the expected calculation with the business team and identify the exact logic that needs to be corrected. Then I would make the code changes in the development environment and perform unit testing with different scenarios, including normal discounts, boundary values, and cases where discounts should not apply.
  3. After successful testing, I would move the change to the QA environment for functional and regression testing. I would also capture the test results, SQL scripts, execution logs, and other required evidence.
  4. Once testing is completed, I would raise a formal change request with the reason for the change, technical details, testing evidence, implementation plan, and rollback plan.
  5. I would obtain the required approvals from the application owner, business team, and change management team before scheduling the production deployment.During the release, I would follow the approved deployment steps, execute the updated procedure, and validate the discount calculations using sample records. I would also monitor the related jobs and reports to make sure everything is working as expected.
  6. If anything goes wrong, I would follow the documented rollback plan and restore the previous stable version of the procedure.
Finally, I would update the change ticket with deployment details, validation evidence, and closure confirmation.
