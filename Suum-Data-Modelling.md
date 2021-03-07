Below is the Draft for data schema for the Mongo DB

**User Collections**

```
{
   "user":{
      "_id":"(generated id by Mongo)",
      "Name":"string",
      "Password":"string",
      "Email":"string",
      "Notifications":"boolean",
      "Habits":[
         "habit_id(id_string)",
         "habit_id(id_string)"
      ]
   }
}

```



**Mindfulness Tips Collections**

```
{
   "mindfulnessTips":{
      "_id":"(generated id by Mongo)",
      "contentTitle":"trin",
      "content":"string",
      "contentLink":"string"
   }
}
```

**Habits Collection**

```
{
   "Habit":{
      "_id":"(generated id by Mongo)",
      "habitName":"string",
      "habitAssignedDateTime":"date string",
      "habitComplete":"boolean",
      "habitCompletionDateTime":"date string",
      "stashed":"boolean",
      "user_id":"user_id"
   }
}
```
