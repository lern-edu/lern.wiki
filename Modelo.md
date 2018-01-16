# User
## Model
```js
{
  _id: String
  roles: [String],
  emails: [Object],
  services: [Object],
  profile: {
    name: String,
    firstName: String,
    lastName: String,
    gender: String,
    role: String,
    companies: [Object],
    cousers: [String],
    tests: [String],
  }
}
```
## Helpers
- getRole
- getRoles
- getEmail
- getSocialEmail
- getSettingsRoute
- getHomeRoute
- getSetupRoute
- getFullName

## Hooks
- beforeSave - *Set full name*

# Company Model
## Model
```js
{
  _id: String,
  admins: [String], \\ Reference for _id
  name: String,
  plan: Object, \\ Optional for now
  users: [String], \\ Optional
  tags: [String] \\ Reference for _id
}
```
## Hooks
- afterSave - *Update company on user and course model*

## Tag Model
### Model
```js
{
 _id: String,
 name: String,
 parents: [String], \\ Optional
 childrens: [String], \\ Optional
}
```

## Couse Model
### Model
```js
{
  _id: String,
  name: String,
  company: String,
  author: Object,
  admins: [Object],
  createdAt: new Date(),
  students: [Object],
  info: Object,
}
```

Tests Model
```
{
  _id:  ytta678fdsyua,
  users: [Object],
  course: _id,
  cratedBy: Object,
  tags: [Object],
  pages: [[{content}]],
  timeout: String,
  timeoutType: string,
  correctionType: string,
}
```

## Post Model
### Model
```
{
  _id: String,
  name: String,
  tag: Object,
  type: String,
  data: [Object],
  createdBy: Object,
  comments: [Object]
}
```

Correction Model
```
{
  _id: rew90ujfdsw,
  attempt: Object,
  corrector: Object,
  corrected: _id
  evaluation Object,
  comments: String,
  finalGrade: Number,
  feedback: bool
}
```

Question Model
```
{
  _id: rew90ujfdsw,
  name: String,
  tag: Object,
  type: String,
  data: [],
  answer: ?,
  createdBy: Object,
  criteria: {timeRange: [{initial, final, score}], done: bool, moves: Number, correct: bool, level: Object, classification: Object, weight: [Object]}
}
```
