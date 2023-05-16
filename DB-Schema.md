# The Comic Stand Club DB
![The_Comic_Stand_Club](https://github.com/rajahwu/the_comic_stand_club/assets/88601551/40706dbd-250d-4d51-8038-f3980f72488e)


[View Docs](https://dbdocs.io/rajahwu/The_Comic_Stand_Club)

|Users | |
|----------- | ----------- |
| id | Primary key of the user. |
| username | Site unique name of the user. |
| email | Email address of the user. |
| hashed_password | Hashed password of the user. |


| Clubs | |
|----------- | ----------- |
| id | Primary key of the club. |
| name | Name of the club. |
| description | Description of the club. |
| image_url | URL of the club's image. |
| owner_id | Foreign key referencing the user who owns the club. |

| ClubMemberships | |
|----------- | ----------- |
| id | Unique identifier for the club membership. |
| club_id | Foreign key referencing the club. |
| user_id | Foreign key referencing the user. |

| Stands | |
|----------- | ----------- |
| id | Primary key of the stand. |
| name | Name of the stand. |
| description | Description of the stand. |
| characters | Characters associated with the stand. |
| owner_id | Foreign key referencing the user who owns the stand. |

| Forums | |
|----------- | ----------- |
| id | Primary key of the forum. |
| name | Name of the forum. |
| description | Description of the forum. |
| club_id | Foreign key referencing the club that the forum belongs to. |
| public | Boolean indicating whether the forum is public or not. |

| Comments | |
|----------- | ----------- |
| id | Primary key of the comment. |
| text | Text content of the comment. |
| user_id | Foreign key referencing the user who made the comment. |

| ForumComments | |
|----------- | ----------- |
| id | Primary key of the forum comment. |
| forum_id | Foreign key referencing the forum that the comment belongs to. | 
| comment_id | Foreign key referencing the comment. |

