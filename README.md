MongoDB Task

Design database for Zen class programme
users
codekata
attendance
topics
tasks
company_drives
mentors

Find all the topics and tasks which are thought in the month of October
Find all the company drives which appeared between 15 oct-2020 and 31-oct-2020
Find all the company drives and students who are appeared for the placement.
Find the number of problems solved by the user in codekata
Find all the mentors with who has the mentee's count more than 15
Find the number of users who are absent and task is not submitted  between 15 oct-2020 and 31-oct-2020


QUERY:
## User
db.createCollection('users);
db.users.insertMany(
  [{
    name:"Arun",
  email:"arunk@gmail.com"
  },{
    name:"Priya",
  email:"priya@gmail.com"
  }]
)
{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId('6938433563db674c270e1a01'),
    '1': ObjectId('6938433563db674c270e1a02')
  }
}

## CodeKata
db.createCollection('codekata');
db.codekata.insertMany(
  [
    {
      "user_id":ObjectId("6938433563db674c270e1a01"),
      "problems_solved":120
    },
    {
      "user_id":ObjectId("6938433563db674c270e1a02"),
      "problems_solved":80
    },
  ]
)
{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId('693843c563db674c270e1a03'),
    '1': ObjectId('693843c563db674c270e1a04')
  }
}

## Attendance

db.createCollection('attendance');
db.attendance.insertMany(
  [
  {
    "user_id": ObjectId("6938433563db674c270e1a01"),
    "date": ISODate("2020-10-16T00:00:00Z"),
    "status": "absent"
  },
  {
    "user_id": ObjectId("6938433563db674c270e1a02"),
    "date": ISODate("2020-10-20T00:00:00Z"),
    "status": "present"
  }
]

)
{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId('69384f5f63db674c270e1a10'),
    '1': ObjectId('69384f5f63db674c270e1a11')
  }
}

## Topics

db.createCollection('topics');
db.topics.insertMany([
  {"topic":"MongoDB", "taught_date": ISODate('2020-10-16T00:00:00Z')},
  {"topic":"NodeJS", "taught_date": ISODate('2020-10-20T00:00:00Z')}
])
{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId('6938457463db674c270e1a09'),
    '1': ObjectId('6938457463db674c270e1a0a')
  }
}

## Tasks
db.createCollection('tasks')
db.tasks.insertMany(
  [
  {
    "topic_id": ObjectId("6938457463db674c270e1a09"),
    "task_name": "MongoDB Task",
    "submitted": false,
    "date": ISODate("2020-10-18T00:00:00Z")
  },
  {
    "topic_id": ObjectId('6938457463db674c270e1a0a'),
    "task_name": "NodeJS CRUD Task",
    "submitted": true,
    "date": ISODate("2020-10-22T00:00:00Z")
  }
]

)
{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId('6938465563db674c270e1a0b'),
    '1': ObjectId('6938465563db674c270e1a0c')
  }
}

## Company_drives
db.createCollection('company_drives');
db.company_drives.insertMany(
  [
  {
    "company": "Google",
    "drive_date": ISODate("2020-10-20T00:00:00Z"),
    "students": [
      { "$oid": "6938433563db674c270e1a01" },
      { "$oid": "6938433563db674c270e1a02" }
    ]
  },
  {
    "company": "Amazon",
    "drive_date": ISODate("2020-10-28T00:00:00Z"),
    "students": [
      { "$oid": "6938433563db674c270e1a02" }
    ]
  }
]

)
{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId('6938475863db674c270e1a0d'),
    '1': ObjectId('6938475863db674c270e1a0e')
  }
}

## Mentors
db.createCollection('mentors');
db.mentors.insertOne({
  "name":"Sanjay",
  "mentee_count":20
})
{
  acknowledged: true,
  insertedId: ObjectId('693847b463db674c270e1a0f')
}

## 1.Find all the topics and tasks which are thought in the month of October.
db.topics.find({
  taught_date: {
    $gte: ISODate("2020-10-01"),
    $lte: ISODate("2020-10-31")
  }
});
## output
{
  _id: ObjectId('6938457463db674c270e1a09'),
  topic: 'MongoDB',
  taught_date: 2020-10-16T00:00:00.000Z
}
{
  _id: ObjectId('6938457463db674c270e1a09'),
  topic: 'MongoDB',
  taught_date: 2020-10-16T00:00:00.000Z
}


db.tasks.find({
  date: {
    $gte: ISODate("2020-10-01"),
    $lte: ISODate("2020-10-31")
  }
});

## Output
{
  _id: ObjectId('6938465563db674c270e1a0b'),
  topic_id: ObjectId('6938457463db674c270e1a09'),
  task_name: 'MongoDB Task',
  submitted: false,
  date: 2020-10-18T00:00:00.000Z
}
{
  _id: ObjectId('6938465563db674c270e1a0c'),
  topic_id: ObjectId('6938457463db674c270e1a0a'),
  task_name: 'NodeJS CRUD Task',
  submitted: true,
  date: 2020-10-22T00:00:00.000Z
}

## 2. Find all the company drives between 15-Oct-2020 and 31-Oct-2020.
db.company_drives.find({
  drive_date: {
    $gte: ISODate("2020-10-15"),
    $lte: ISODate("2020-10-31")
  }
});
## Output

{
  _id: ObjectId('6938475863db674c270e1a0d'),
  company: 'Google',
  drive_date: 2020-10-20T00:00:00.000Z,
  students: [
    ObjectId('6938433563db674c270e1a01'),
    ObjectId('6938433563db674c270e1a02')
  ]
}
{
  _id: ObjectId('6938475863db674c270e1a0e'),
  company: 'Amazon',
  drive_date: 2020-10-28T00:00:00.000Z,
  students: [
    ObjectId('6938433563db674c270e1a02')
  ]
}

## 3. Find all company drives AND the students who appeared
db.company_drives.aggregate([
  {
    $lookup: {
      from: "users",
      localField: "student_ids",
      foreignField: "_id",
      as: "students"
    }
  }
]);

## Output
{
  _id: ObjectId('6938475863db674c270e1a0d'),
  company: 'Google',
  drive_date: 2020-10-20T00:00:00.000Z,
  students: []
}
{
  _id: ObjectId('6938475863db674c270e1a0e'),
  company: 'Amazon',
  drive_date: 2020-10-28T00:00:00.000Z,
  students: []
}

## 4. Find the number of problems solved by each user in Codekata.
db.codekata.aggregate([
  {
    $lookup: {
      from: "users",
      localField: "user_id",
      foreignField: "_id",
      as: "user"
    }
  },
  {
    $project: {
      _id: 0,
      user: { name: 1 },
      problems_solved: 1
    }
  }
]);

## Output
{
  problems_solved: 120,
  user: [
    {
      name: 'Arun'
    }
  ]
}
{
  problems_solved: 80,
  user: [
    {
      name: 'Priya'
    }
  ]
}
{
  user: [
    {
      name: 'Arun'
    }
  ]
}
{
  user: [
    {
      name: 'Priya'
    }
  ]
}

## 5. Find all mentors with mentee count > 15.

db.mentors.find({
  mentee_count: { $gt: 15 }
});

# output
{
  _id: ObjectId('693847b463db674c270e1a0f'),
  name: 'Sanjay',
  mentee_count: 20
}

## 6. Find number of users who are absent AND task not submitted between 15-Oct and 31-Oct.

Absent users:

db.attendance.find({
  status: "absent",
  date: {
    $gte: ISODate("2020-10-15"),
    $lte: ISODate("2020-10-31")
  }
});
Output:
{
  _id: ObjectId('6938507863db674c270e1a12'),
  user_id: ObjectId('6938433563db674c270e1a01'),
  date: 2020-10-16T00:00:00.000Z,
  status: 'absent'
}

Users who did NOT submit task:

db.tasks.find({
  submitted: false,
  date: {
    $gte: ISODate("2020-10-15"),
    $lte: ISODate("2020-10-31")
  }
});
#output
{
  _id: ObjectId('6938465563db674c270e1a0b'),
  topic_id: ObjectId('6938457463db674c270e1a09'),
  task_name: 'MongoDB Task',
  submitted: false,
  date: 2020-10-18T00:00:00.000Z
}

To get COUNT:

db.attendance.countDocuments({
  status: "absent",
  date: { $gte: ISODate("2020-10-15"), $lte: ISODate("2020-10-31") }
});

output:
1

db.tasks.countDocuments({
  submitted: false,
  date: { $gte: ISODate("2020-10-15"), $lte: ISODate("2020-10-31") }
});
output:1




