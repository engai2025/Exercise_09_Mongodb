# Exercise 09 (Mongodb)


# 1. Insert 3 students with field

db.students.insertMany([
  {
    name: "Omar Jibril Abdiqadir",
    email: "omartood@gmail.com",
    points: 50,
    courses: ["Math", "Physics"]
  },
  {
    name: "abdirahman",
    email: "abdirahman@gmail.com",
    points: 70,
    courses: ["Chemistry", "Biology"]
  },
  {
    name: "Mohamed",
    email: "Mohamed@gmail.com",
    points: 40,
    courses: ["History", "English"]
  }
])

# 2. Use $set to update one email

db.students.updateOne(
  { name: "Omar Jibril Abdiqadir" },
  { $set: { email: "omartood@gmail.com" } }
)

# Use $inc to increase points

db.students.updateOne(
  { name: "Mohamed" },
  { $inc: { points: 10 } }
)


# 4. Use $push to add a new course

db.students.updateOne(
  { name: "abdirahman" },
  { $push: { courses: "Geography" } }
)


# 5. Use $pull to remove a course

db.students.updateOne(
  { name: "abdirahman" },
  { $pull: { courses: "Biology" } }
)

# 6. BONUS: Combine $set, $inc, and $push

db.students.updateOne(
  { name: "abdirahman" },
  {
    $set: { email: "abdirahman@gmail.com" },
    $inc: { points: 5 },
    $push: { courses: "Computer Science" }
  }
)