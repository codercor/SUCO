# SUCO

A social application I built in 2020 to explore two ways of moving data between a browser and a Node.js server. Express handles user profiles and posts. Socket.IO carries real-time chat messages.

## Follow a request or a message

- **Profile and feed.** Start with [app.js](app.js) and follow the [user](controllers/userController.js) and [post](controllers/postController.js) controllers to the [data models](models).
- **Chat.** Compare the [browser chat code](frontend/js/chat.js) with the [Socket.IO server](chatServer.js) and [message model](models/messageModel.js).

This is a snapshot of an early project. Review its dependencies and configuration before running it locally, and use sample accounts and messages.
