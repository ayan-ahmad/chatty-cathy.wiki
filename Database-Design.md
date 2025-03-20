# Database Design

## Entity Relationship Diagram

![image](https://github.com/user-attachments/assets/bc9ca3be-209e-4956-bc03-856925501fa1)

## Schema

Poster(<u>posterId</u>, userName)

Post(<u>postId</u>, content)

Posts(<u>userPosted</u>\*, <u>postPosted</u>\*)

Follows(<u>follower</u>\*, <u>followed</u>\*)
