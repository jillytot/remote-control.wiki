User Model: 

```js
{
    username: “name of user”,
    check_username: “stored in db as lowercase username” //internal
    id: “unique identifier”,
    created: “timestamp”,
    type: [“global mod”, “staff”], // To be deprecated & moved into status
    status: {
        {
            server_id: “status pertaining to this server”,
            timeout: bool,
            types: [“moderator”, “editor”],
        },
        { /* Status for additional servers */ }
    },
    settings: {
        {
            server_id: “Global,
            or robot_server id”,
            color: “custom user color”,
        },
        { /* Settings for additional servers */ }
    }
        session: { /* Store the current session for validation */ },
}
```