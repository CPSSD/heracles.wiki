A list of ideas for features and changes to cerberus. This list will frequently change and ideas listed here will not necessarily be implemented.

# User library

- [x] Rust implementation
- [ ] C implementation
- [ ] Go implementation

# Security and authentication

- [ ] Custom user system
- [ ] LDAP integration
- [ ] TLS support

# Reliability

- [x] Restart of failed tasks
- [x] Serialisation of master state
- [ ] Master redundancy (could replace state serialisation)
- [ ] Restart of tasks where necessary data is inaccessible

# Network

- [ ] Distributed message queue (RabbitMQ most likely)

# Input/Output

- [ ] [[Support for different data formats|Data Formats]]
    - [ ] Binary files
        - [ ] Protobuf
        - [ ] BSON
    - [ ] Text files
        - [ ] Lines
        - [ ] Key-value pairs
        - [ ] JSON
    - [ ] Databases
        - [ ] PostgreSQL
        - [ ] Redis

# Monitoring

- [ ] Time-series metrics
- [ ] Master status page

# UX

- [x] CLI
- [ ] Dashboard