Here, we keep track of all topics discussed and decisions taken during scrums or sprint plannings, as well as impromptu meetings.

## 2020-01-17 Meeting 1 - In-person
### Participants: Nathan, Alya, Jasen, Pierre-Alexis, Jean-Philippe
### Meeting Length: 80 mins
### Topics
- Introductions
- Tech to be used for the project
- Feature brainstorming
- GitHub familiarisation
- Like/Dislike System (Classic upvote/downvote vs. swipe left/right)
- Normal feed and Hot feed (featured in the post is popular enough - determined by the number of likes/dislikes)
- Reporting system (for inappropriate content)
- The team will be using Discord to communicate 

### Decisions
- Java will be used as the project's general-purpose programming language
- The software will be a web app
- A rating system will be implemented to allow the filtering of good/bad content. (TA Approved)
- We will have a Hot feed displaying the most popular posts based on the number of likes and dislikes
- The rating system will be used in the "Posting Cooldown" feature. This feature will dictate the amount of time a user must wait in between posts. A user's posting cooldown will decrease as his post rating average goes up, or increase if his post rating average goes down. (TA Seal of Approval :+1:)
- We will implement a reporting system to regulate the content (nothing inappropriate)
- Posts can be a single picture, plain text or a combination of both.

### Questions
- None for the moment

## 2020-01-18 Meeting 2 - Discord Discussion
### Participants: Nathan, Alya, Jasen, Pierre-Alexis, Jean-Philippe
### Meeting Length: 60 mins
### Topics
- Discover feed vs. Hot feed
- Use of hashtags
- post privacy

### Decisions
- We decided in the end to not have a Hot feed (where the most popular posts of the people the user follows would be displayed) since it would be redundant to have two feeds (Hot and normal feed) displaying the same content, just in a different order. Instead, we decided we would have a Discover feed which would enable users to discover new content through hashtag searches.
- For posts to be visible to the public (i.e. a user could find a post even if they are not following that account if and only if there was a hashtag added to the post), it is necessary to be able to classify these posts, and this will be done through the usage of hashtags.
- Unless the user adds a hashtag to their post, their posts will only be visible to their followers (i.e. The only way to see a post is to have it in your normal feed, meaning you are following that user, or through a hashtag search). This enables users to have control over their content to decide which posts they want others to be able to discover, and which they want to share privately with their followers.

### Questions
- To maintain the privacy of posts (according to whether a hashtag is included within the post or not), this would mean that when viewing the profile of a user, the content should not be displayed, or only posts with a hashtag are to be displayed. The latter is likely to be the better solution, this way a user could decide to follow an account based on the content they publish, rather than not being able to see any of the content when viewing the profile page.

## 2020-01-24 Meeting 3 - In-person
### Participants: Nathan, Alya, Jasen, Pierre-Alexis, Jean-Philippe
### Meeting Length: 45 mins
### Topics
- Implementation of the rating system
- Database planning (User fields, Post fields)

### Decisions
**DB**
- User will have: UserID, Password, Email(optional), Rating
- User Settings: Dark/Light Mode, Private/Public User
- Posts will have: PostID, Image or Text Content, Rating, Discoverable
- Follower Table
- Following Table
- Comments will be their own table and will be linked to the post via a key

**Platform**
- Usernames are unique
- Usernames will be freed when the account is deleted

### Questions
N/A

## 2020-01-24 Meeting 4 - In-person
### Participants: Nathan, Alya, Jasen, Pierre-Alexis, Jean-Philippe
### Meeting Length: 50 mins
### Topics
- Picture Storage via relative paths.
- User Stories and sub-task.

### Decisions
- Pictures (.JPG / .PNG) will be stored in a distinct DB. Posts will fetch their respective pictures via the file path store within the post. (Path will be stored on as text)

### Questions
N/A

## 2020-02-07 Meeting 5 - In-person
### Participants: Nathan, Alya, Jasen, Pierre-Alexis, Jean-Philippe
### Meeting Length: 30 mins
### Topics
- Database options
- Defining User Stories and Tasks for the remainder of the Sprint
- CI

### Decisions
- Nothing noteworthy

### Questions
N/A

## 2020-02-10 Meeting 6 - Discord Meeting
### Participants: Nathan, Alya, Jasen, Pierre-Alexis, Jean-Philippe
### Meeting Length: 45 mins
### Topics
- Progress Update
- Reassigning issues
- Continuous Integration Configuration and Test Plan

### Decisions
N/A

### Questions
N/A

## 2020-02-12 Meeting 7 - Discord Meeting
### Participants: Nathan, Alya, Jasen, Pierre-Alexis, Jean-Philippe
### Meeting Length: 30 mins
### Topics
- Sprint Review
- Closing Issues (GitHub Keywords)
- CI builds are up and running.

### Decisions
- Dropping Java, Unit tests will be in PHP

### Questions
N/A

## 2020-02-13 Meeting 8 - Discord Meeting
### Participants: Nathan, Alya, Jasen, Pierre-Alexis, Jean-Philippe
### Meeting Length: 45 mins
### Topics
- Sprint Planning
- Demo Planning
- Absolute vs. Relative Path
- Folder Structure Rework

### Decisions
N/A

### Questions
N/A

## 2020-02-14 Meeting 8 - In-Person Meeting
### Participants: Nathan, Alya, Jasen, Pierre-Alexis, Jean-Philippe
### Meeting Length: 30 mins
### Topics
- Sprint 2 Review
- Sprint 3 Planning

### Decisions
N/A

### Questions
N/A

## 2020-02-21 Meeting 9 - In-Person Meeting
### Participants: Nathan, Alya, Jasen, Pierre-Alexis, Jean-Philippe
### Meeting Length: 30 mins
### Topics
- Sprint 3 scrum
- Demonstrated to TA latest progress
- Clarified some user stories
- Will need to do a block diagram

### Decisions
N/A

### Questions
- Does the app need to be public or can it be local? TA: it can be local

## 2020-02-24 Meeting 10 - Discord Meeting
### Participants: Nathan, Alya, Jasen, Pierre-Alexis, Jean-Philippe
### Meeting Length: 25 mins
### Topics
- Scrum
- Discussion on coding practices
- Travis CI Problems

### Decisions
N/A

### Questions
N/A

## 2020-03-01 Meeting 11 - Discord Meeting
### Participants: Nathan, Alya, Jasen, Pierre-Alexis, Jean-Philippe
### Meeting Length: 40 mins
### Topics
- Restructuring Code into classes, namespaces etc.
- Travis CI Problems
- New Unit Tests

### Decisions
- Code overhaul. Broke everything :) 

### Questions
N/A

## 2020-03-05 Meeting 12 - Discord Meeting
### Participants: Nathan, Alya, Jasen, Pierre-Alexis, Jean-Philippe
### Meeting Length: 20 mins
### Topics
- Sprint Review
- Finishing core features
- Integration of feed pages

### Decisions
N/A

### Questions
N/A

## 2020-03-06 Meeting 13 - In-person Meeting
### Participants: Nathan, Alya, Jasen, Pierre-Alexis, Jean-Philippe
### Meeting Length: 30 mins
### Topics
- Discussion of what's left to do
- Logging bugs into GitHub
- Planning new unit tests

### Decisions
- Dropping the Instant Messaging feature due to time constraint 

### Questions
N/A

## 2020-03-13 Meeting 14 - Discord Meeting
### Participants: Nathan, Alya, Jasen, Pierre-Alexis, Jean-Philippe
### Meeting Length: 30 mins
### Topics
- Discussion name convention that will be used
- Discussion of tasks left to do
- Assignment of tasks remaining

### Decisions
See [Coding Standards](https://github.com/Aeroponz/SOEN341/wiki/Coding-Standards)

### Questions
N/A

## 2020-03-18 Meeting 15 - Discord Meeting
### Participants: Nathan, Alya, Jasen, Pierre-Alexis, Jean-Philippe
### Meeting Length: 30 mins
### Topics
- Discussion of tasks left to do
- Sprint 4 planning

### Decisions
N/A

### Questions
N/A

## 2020-03-25 Meeting 16 - Discord Meeting
### Participants: Nathan, Alya, Jasen, Pierre-Alexis, Jean-Philippe
### Meeting Length: 15 mins
### Topics
- Scrum

### Decisions
N/A

### Questions
N/A

## 2020-03-31 Meeting 17 - Discord Meeting
### Participants: Nathan, Alya, Jasen, Pierre-Alexis, Jean-Philippe
### Meeting Length: 40 mins
### Topics
- Final Presentation organization
- Review of Sprint 4.
- Review of Backlog

### Decisions
N/A

## 2020-04-02 Meeting 18 - Discord Meeting
### Participants: Nathan, Alya, Jasen, Pierre-Alexis, Jean-Philippe
### Meeting Length: 60 mins
### Topics
- Final Presentation slide finalization
- Presentation dry run
- Final report division of labour

### Decisions
N/A

### Questions
N/A