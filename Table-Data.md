coordinator -tbl
================
id,name,
address, phone,
co_ord_exp_level,
co_ord_experience,
co_ord_comission,
event_id,
activity_start_date, 
activity_end_date
event_amount,
event_discount_amt,
activity_status,
activity_description,
is_event_cancelled,
event_cancellation_reason,
event_cancelled_date,
is_event_finished,
no_of_events,
is_co_ord_available,
third_party_co_ord,
third_party_payment,
is_third_party,


status_lookup - tbl
====================
id, desciption,

1- customer booked,
2- coordinator allocated,
3- coordinator approved,
3- processing activity,
4- activity completed,
5- event cancelled,
6- event rejected,
7- event completed,


notification - tbl
====================
id,
name,
desciption,
eventId,
messageTemplate,
subjectTemplate,
notificationRecipients,
isDisabled,