# The Comic Stand Club DB
![The_Comic_Stand_Club](https://github.com/rajahwu/the_comic_stand_club/assets/88601551/40706dbd-250d-4d51-8038-f3980f72488e)


[See Docs](https://dbdocs.io/rajahwu/The_Comic_Stand_Club)

|Users | |
|----------- | ----------- |
| id | int, pk |
| email | varchar |
| hashed_password |


| Clubs | |
|----------- | ----------- |
| id | int, pk |
| name | varchar |
| description | varchar |
|image_url | varchar |
| owner_id | int |

| ClubMemberships | |
|----------- | ----------- |
| id | int |
| club_id | int |
| user_id | int |

| Stands | |
|----------- | ----------- |
| id | int, pk |
| name | varchar |
| description | varchar |
| characters | varchar |
| user_id | int |

| Forums | |
|----------- | ----------- |
| id | int, pk |
| name | varchar |
| description | varchar |
| club_id | int |
| public | bool |

| Comments | |
|----------- | ----------- |
| id | int, pk |
| text | varchar |
| user_id | int |

| ForumComments | |
|----------- | ----------- |
| id | int, pk |
| forum_id | int 
| comment_id | int |

