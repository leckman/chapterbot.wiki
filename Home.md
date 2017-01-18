Welcome to the chapterbot wiki!

# Data Models #############

## User

    name: String,
    school_email: String,
    personal_email: String,
    email_preferences: [String],
    password: String,
    pledge_class: String,
    graduation_date: String;
    roles: [{ type: Schema.ObjectId, ref: 'Role' }],
    personal_permissions: [{ type: Schema.ObjectId, ref: 'Permission' }]

## Role

    term_start: Date,
    term_end: Date,
    min_num_users: Number,
    max_num_users: Number,
    permissions: [{ type: Schema.ObjectId, ref: 'Permission'}]

## Permission

`permission: String`

## Requirement

    item: String,
    deadline: Date,
    assigned: [{ type: Schema.ObjectId, ref: 'User' }]

## Event

    name: String,
    organizer: { type: Schema.ObjectId, ref: 'User' },
    requirements: [{ type: Schema.ObjectId, ref: 'Requirement' },
    when: Date,
    is_recruitment: Boolean

