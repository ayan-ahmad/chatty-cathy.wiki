# Database Design

## Entity Relationship Diagram

![image](https://github.com/user-attachments/assets/ea7da0cc-3723-449c-a21e-f4cb51bc2bdf)

## Schema

User(<u>userId</u>, userName)

Post(<u>postId</u>, content)

Posts(<u>poster</u>\*, <u>postPostId</u>\*)

Follows(<u>follower</u>\*, <u>followed</u>\*)
