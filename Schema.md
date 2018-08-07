
## ```User``` 
| ```Column``` | ```Data-type``` | ```Details``` |
| :---  |     :---   |     :--- |
|  ```id```   | integer     | not null, primary key    |
|  ```nickname```   | string     | optional    |
| ```e-mail```   | string      | not null, indexed, unique    |
|  ```username```  | string     | not null, indexed  |
|  ```avatar_url``` |	string |	default image url   |
|  ```password_digest```  | string     | not null    |
|  ```session_token```  | string     | not null, indexed, unique    |
|  ```username_salt```  | integer     | not null, indexed, unique    |


- indexed on: e-mail, username, session-token
- avatar url will start with default image to be replaced

## ```Server``` 
| ```Column``` | ```Data-type``` | ```Details``` |
| :---  |     :---   |     :--- |
|  ```id```   | integer     | not null, primary key    |
| ```admin_id```   | integer      | not null, foreign key    |
|  ```name```  | string     | not null, indexed  |
|  ```topic```  | string     | optional  |
|  ```icon_url``` |	string |	default image url   |


## ```Channel``` 
| ```Column``` | ```Data-type``` | ```Details``` |
| :---  |     :---   |     :--- |
|  ```id```   | integer     | not null, primary key    |
| ```server_id```   | integer      | foreign key, optional    |
|  ```name```  | string     | not null, indexed  |
|  ```type```  | integer     | not null, type can be group, dm, voice  |
|  ```user_limit```  | integer     | not null, depends on type    |
|  ```last_message_id```  | integer     | not null     |

- optional parent ID for sub-channels
- channels without parent IDs direct messages. 
- channels with parent IDs will be nested under parent channels. 
- user limit determined by type of channel.(voice, general, DM, group)


## ```Messages```
| ```Column``` | ```Data-type``` | ```Details``` |
| :---  |     :---   |     :--- |
|  ```id```   | integer     | not null, primary key    |
| ```author_id```   | integer      | not null   |
|  ```channel_id```  | integer     | not null, unique  |
|  ```content``` |	string |	not null  |

# ```Joins-tables```
## ```channel_memberships```
| ```Column``` | ```Data-type``` | ```Details``` |
| :---  |     :---   |     :--- |
|  ```id```   | integer     | not null, primary key    |
| ```channel_id```   | integer      | not null, foreign key    |
| ```User_id```   | integer      | not null, foreign key    |

- indexed [user_id, channel_id], each user can only be part of each channel once.

## ```friendships```
| ```Column``` | ```Data-type``` | ```Details``` |
| :---  |     :---   |     :--- |
|  ```id```   | integer     | not null, primary key    |
| ```user1_id```   | integer      | not null, foreign key    |
| ```user2_id```   | integer      | not null, foreign key    |