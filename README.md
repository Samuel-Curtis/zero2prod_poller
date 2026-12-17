# What is this?

This project is being built as I read through the book **Zero to Production in Rust** by **Luca Palmieri**. The book walks through building a production-grade Newsletter API. As I read through the book, I will take lessons learned and apply them to building a different product, the reason being that I don't want to simply copy code line by line. I learn best by doing and building.

Check out the book! 
[Zero to Production in Rust - Luca Palmieri](https://www.zero2prod.com/index.html)

# Poller V1

In summary, Poller is a polling application that supports two different kinds of users: Pollsters who create polls, and Voters who vote on polls. Pollsters can create multiple choice polls and Voters can cast their votes. The API should support the following:
- Create, Read, Update, and Delete both Pollster and Voter users.
- Allow Pollster users to Create, Read, and Delete Polls.
- Allow Voters Read Polls, and cast votes on Active polls.

# Future Featurs
After V1 I intend to continue building. Some features I would like to implement later down the line include but are not limited to:
- Allow Pollsters to restrict which users or groups can view & vote on Polls.
- Support different types of Polls such as Multi-Select, Ranked Choice, Free form (open text field to allow users to type their own answers rather than be restricted to choices)
- Explore Inclusive Accountability, allowing Voters to check that their votes were counted correctly in the poll, without revealing their identity or exposing their response to other voters.
