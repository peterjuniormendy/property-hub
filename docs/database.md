# Database Rules and Relationships

This document describes the business rules, relationships and deletion behaviour of the PropertyHub database. It explains how the database tables interact and how records should be managed.

## Users and Properties

### Business Rules

A user can own multiple properties.
Each property must belong to exactly one user.
The properties.user_id field references users.user_id.
Only users with the seller role should be allowed to create and manage property listings.
Buyers can browse properties and submit enquiries but cannot manage properties they do not own.
Admin users have administrative privileges, as defined by the application's authorisation rules.
Only the owner of a property can mark it as sold.
When a property is sold, its status must change from active to sold.
The sold_at field records when the property was marked as sold.

Relationship: One user can have many properties, but each property has one owner.

## Properties and Property Images

### Business Rules

A property can have multiple images.
Each property image must belong to one property.
The property_images.property_id field references properties.property_id.
Each image record stores the URL pointing to the property's image.
A property can have no images or multiple images.
Relationship: One property can have many images, but each image belongs to one property.

Delete Rule: Cascade

When a property is permanently deleted, all images associated with that property must also be deleted.

Reason: This prevents orphaned image records that reference a property that no longer exists.

## Users and Enquiries

### Business Rules

A user can submit multiple property enquiries.
Each enquiry must belong to one user.
Each enquiry must reference one property.
The enquiries.user_id field identifies the user who submitted the enquiry.
The enquiries.property_id field identifies the property being enquired about.
Users can enquire about properties owned by other users.
A property can receive multiple enquiries from different users.
Enquiries should only be accepted for properties with an active status.
Enquiries for properties marked as sold must be rejected.

Relationship: One user can submit many enquiries, and one property can receive many enquiries. Each enquiry belongs to one user and one property.

Delete Rule: Cascade

When a property is permanently deleted, all enquiries associated with that property must also be deleted.

Reason: This prevents enquiries from referencing properties that no longer exist.

## Enquiries and Replies

### Business Rules

An enquiry can have multiple replies.
Each reply must belong to one enquiry.
Each reply must be associated with the user who submitted it.
The replies.enquiry_id field references enquiries.enquiry_id.
The replies.user_id field references users.user_id.
The property owner or an authorised user should be able to respond to an enquiry.
The original enquirer should be able to view replies to their enquiry.
Replies should maintain a record of the conversation associated with an enquiry.

Relationship: One enquiry can have many replies, but each reply belongs to one enquiry.

Delete Rule: Cascade

When an enquiry is permanently deleted, all replies associated with that enquiry must also be deleted.

Reason: This prevents replies from existing without their original enquiry.

## Users and Notifications

### Business Rules

A user can receive multiple notifications.
Each notification must belong to one user.
A notification can optionally reference a property.
The notifications.user_id field identifies the notification recipient.
The notifications.property_id field identifies the related property, where applicable.
Notifications can relate to property enquiries, replies or other relevant property activities.

Relationship: One user can have many notifications, but each notification belongs to one user. A property can also be associated with multiple notifications.

Delete Rule: Set Null

When a property is permanently deleted, the notifications.property_id field must be set to NULL for notifications associated with that property.

Reason: The notification itself remains in the database because it belongs to the user, and its history may still be useful.

## User Deletion and Data Retention

### Business Rules

Users should be soft-deleted rather than permanently deleted during normal account deletion.
The users.deleted_at field records when an account was deleted.
When a user requests account deletion, the application should set deleted_at instead of immediately removing the user record.
Soft-deleted users should no longer be able to authenticate or perform normal account activities.
Their existing property, enquiry, reply and notification records remain associated with their account unless separate retention or deletion rules apply.
Soft deletion preserves historical relationships and prevents accidental loss of related records.

Delete Rule: Soft Delete

When a user account is deleted, the application updates the deleted_at field instead of physically deleting the user record.

Reason: This preserves historical records and maintains existing foreign key relationships.

## Database Constraints and Validation Rules

### Users

Every user must have a unique email address.
Email addresses are required.
Passwords must be stored as securely hashed values, never as plain text.
A user's role must be one of the defined values: admin, buyer or seller.

### Properties

Every property must have an owner.
Every property must have a name, location and price according to the application's validation rules.
The number of bedrooms is required.
The number of bedrooms cannot be negative.
Property status must be either active or sold.
The sold_at field should be populated when a property is marked as sold and remain NULL while it is active.

### Property Images

Every image must reference an existing property.
Image URLs must be valid and point to accessible image resources.

### Enquiries

Every enquiry must reference an existing user and property.
Enquiry messages must not be empty.
Enquiries must not be submitted for properties marked as sold.

### Replies

Every reply must reference an existing enquiry and user.
Reply messages must not be empty.

### Notifications

Every notification must reference an existing user.
A notification may reference a property, but the property reference is optional.

## Summary of Relationships and Delete Rules

| Relationship                 | Cardinality | Delete Behaviour       |
| ---------------------------- | ----------- | ---------------------- |
| Users → Properties           | One-to-many | Users are soft-deleted |
| Properties → Property Images | One-to-many | Cascade                |
| Users → Enquiries            | One-to-many | Users are soft-deleted |
| Properties → Enquiries       | One-to-many | Cascade                |
| Enquiries → Replies          | One-to-many | Cascade                |
| Users → Replies              | One-to-many | Users are soft-deleted |
| Users → Notifications        | One-to-many | Users are soft-deleted |
| Properties → Notifications   | One-to-many | Set Null               |
