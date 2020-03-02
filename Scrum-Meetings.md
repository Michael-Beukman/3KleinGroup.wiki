## 2020/02/27

|               | Did yesterday | Will do Today | Problems            |
| ------------- | ------------- | ------------- | ------------- |
| Michael       |               |  User Stories |                     |
| Guy           |               | Github setup  | Tests not covering  |
| Matthew       | Set up minutes| Finish Minutes|                      |


[2020/02/27, 17:51:35] Matthew: Half way through the minutes

[2020/02/27, 18:17:51] Michael Beukman: Ok thanks. Can I help with anything?

Androidstudio is probably the way to go. Guy is setting up the project

[2020/02/27, 18:26:17] Matthew: Cool, I think I might be a little more swamped than I cared to imagine for tomorrow, would 
you be able to do the user stories once I put them up

[2020/02/27, 18:26:33] Matthew: Once I put up the minutes, I have highlighted he parts that contain them

[2020/02/27, 18:30:06] Michael Beukman: ok sure. Let me know when it's done. I'll do that tomorrow

[2020/02/27, 18:50:27] Matthew: Its up, it is rough but I added colour coding to what I thought was interesting to think 
about at the current stage as well as what our current user stories and future ones are looking like.

[2020/02/27, 18:50:48] Matthew: Hope that it helps

## 2020/02/28

|               | Did yesterday | Will do Today | Problems            |
| ------------- | ------------- | ------------- | ------------- |
| Michael       |  User Stories | Test Coverage fix|  Tests not covering   |
| Guy           |    Github setup| Test Coverage fix   | Tests not covering  |
| Matthew       | Finish Minutes|   Login Start       |                    |


[2020/02/28, 04:48:49] Michael Beukman: Thank you. 
I put up some of the user stories that I could see. I'm not sure if it is good. Please let me know, and I'll modify them if it's bad.

[2020/02/28, 04:49:36] Michael Beukman: @27795366198 I think it's best if you overwrite the master branch with your guy branch. It looks like that's a known bug in coveralls.

[2020/02/28, 06:55:47] Matthew: Thank you Mr Guy. As for the daily scrums over the weekend, I dont think we have to do scrums every day but it has to be ~every 2 days from what I remember. As long as we break up who is going to do what user story it should be fine.

‎[2020/02/28, 07:06:52] Michael Beukman: ‎image omitted

[2020/02/28, 07:47:05] Guy Axelrod: Sounds good. Only thing is, I can't create a pull request since my branch does not share any commits with master. And when I try a rebase I get merge conflicts coz of the files common to both branches😬

[2020/02/28, 07:48:27] Guy Axelrod: So maybe if we just delete all the files currently on master and then rebase my branch and then merge?

[2020/02/28, 07:52:44] Michael Beukman: yeah, I'll do that

[2020/02/28, 07:53:35] Guy Axelrod: Cool


[2020/02/28, 08:00:53] Matthew: I can do the login and sign up.

[2020/02/28, 08:02:27] Michael Beukman: ok. Do you want to use our code from last year's project?

[2020/02/28, 08:03:04] Michael Beukman: Will we be able to do anything else without login?

[2020/02/28, 08:18:49] Guy Axelrod: We can maybe look into nice visual templates

[2020/02/28, 08:28:43] Matthew: It could be but we just would need to think of what would be a good signature, how we 
would transfer it and then how would we allow for you to get back to the original sender

[2020/02/28, 08:29:56] Matthew: So a database would probably be easier, we could try and resolve that later but for now use a login and signup with a database so that we can get the rest of the functions working since he wasn't explicitly asking for a completely peer to peer network

[2020/02/28, 08:37:04] Matthew: I just want to upfront, I am not a 10/10 coder so if I struggle I will try first and then tell you guys, however if I am wrong on something feel free to tell me. Chances are that if it sounds wrong or looks wrong it is. So do not spare me my feelings on that.

[2020/02/28, 09:01:17] Michael Beukman: ok cool. remember to start with tests xD

[2020/02/28, 09:09:50] Matthew: _ree_

[2020/02/28, 09:19:02] Michael Beukman: The code coverage stuff is still broken. The android code coverage tools do not give any code coverage (everything is N/A)

[2020/02/28, 09:22:17] Matthew: yikes

[2020/02/28, 09:23:45] Michael Beukman: 'tis a bit mad

[2020/02/28, 09:31:37] Guy Axelrod: Oof. So cobertura is the problem?

[2020/02/28, 09:32:14] Michael Beukman: jacoco also seems to not work

[2020/02/28, 09:42:46] Guy Axelrod: Ok, I'll work on getting it sorted

[2020/02/28, 09:47:01] Michael Beukman: Cool thanks. I'm also looking into it. Let me know if you make any progress

[2020/02/28, 10:22:18] Michael Beukman: Stuff seems to be less broken when you move all of the cobertura stuff from build.gradle to app/build.gradle. It now says 0% coverage instead of N/A

[2020/02/28, 12:35:59] Michael Beukman: @27795366198

[2020/02/28, 12:36:49] Michael Beukman: @27795366198 Do you know if the android  activity instrumented test ever ran?

[2020/02/28, 12:46:29] Guy Axelrod: I don't think so. Don't you need to use a different testing framework for that (I.e. not JUnit)?

[2020/02/28, 13:45:07] Michael Beukman: It somehow started running. The coverage on that is not good though

[2020/02/28, 14:10:29] Michael Beukman: I can't get the instrumented test coverage to show anything other than 0. Any 
ideas?

[2020/02/28, 17:09:05] Guy Axelrod: Oh nice, at least the other tests are picked up

[2020/02/28, 17:09:55] Guy Axelrod: Those tests need an emulator right?

[2020/02/28, 17:36:24] Matthew: Remember not to worry too much, we are on schedule. Chloe & Jesse's group was told by 
pravesh that the minutes, the meeting, user stories and delegation of them as well as the set up online was all that was needed for this week.

[2020/02/28, 17:36:39] Matthew: We are on track

[2020/02/28, 18:32:33] Guy Axelrod: Sweet, can I get an invite to the taiga project?

[2020/02/28, 18:56:05] Matthew: I thought you were already added as wearedevo

[2020/02/28, 19:00:03] Matthew: @27792691987 could you please add guy, I cant find a way to add a new person

[2020/02/28, 19:08:40] Guy Axelrod: Oh no, you're right. I didn't realize it's integrated with Github


## 2020/02/29

|               | Did yesterday | Will do Today | Problems            |
| ------------- | ------------- | ------------- | ------------- |
| Michael       | Tests fixed   | Backend Planning| Test not all covering |
| Guy           |Tests |  Fronted planning ||
| Matthew       | Login planning |                       |



[2020/02/29, 08:34:41] Michael Beukman: Yeah. The emulator tests are running now, just the coverage is missing xD

[2020/02/29, 08:35:08] Michael Beukman: Ok, should we just delegate then and we're done?

[2020/02/29, 09:25:18] Guy Axelrod: Yeah, sounds good

[2020/02/29, 09:39:41] Michael Beukman: so matthew is on login and sign up.
Do you want to do sending file or notification?
[2020/02/29, 09:59:57] Guy Axelrod: I don't mind either. But are those completely seperable tasks in terms of what's going on in backend?
[2020/02/29, 10:01:43] Michael Beukman: Good point. I think we could design an interface (i.e. when the server receives a file, it calls the notification interface) , so that we can split the tasks.

I'll do sending then, will you work on notifications?
We can communicate when we see that there is conflict

[2020/02/29, 10:15:35] Guy Axelrod: Ok sure, so I'll just make a mock Receiver object that implements some receiver interface. And then we'll only actually integrate those implemented interface methods with the backend when we need to? Or am I misunderstanding

[2020/02/29, 11:17:26] Michael Beukman: This might be easier, but it would be nice if we can finish an entire feature (back and front) at once. Otherwise, we could split the tasks vertically, i.e. you do the front end stuff and I do the backend stuff. What do you think would be best?
[2020/02/29, 11:34:14] Guy Axelrod: I'm thinking a vertical split makes more sense from a consistency view point. Once we've got those established, later sprints we can split self contained features between us?

[2020/02/29, 11:35:32] Michael Beukman: ok. so I'm on backend? How should we design our parts so that they are compatible? Also, when is the deadline for this?

[2020/02/29, 12:12:44] Guy Axelrod: Should we use Firebase Cloud messaging? Then I can try design the front end to cater for that

[2020/02/29, 12:15:22] Guy Axelrod: I would imagine it's due for the next sprint retrospective which is the 30th of March. But not sure

[2020/02/29, 12:17:15] Guy Axelrod: Then at least I can vaguely know what the API to the backend is

[2020/02/29, 12:22:32] Michael Beukman: Are we going to do everything using firebase then?

[2020/02/29, 12:39:29] Guy Axelrod: Not sure, do you reckon there's something better/easier?

[2020/02/29, 12:44:51] Guy Axelrod: Also, we don't have a receive user story. Shouldn't we deal with that before the notify sender and grant access

[2020/02/29, 12:52:32] Michael Beukman: I'm not sure. Last time I used firebase (as the database), everything just went to hell pretty fast

[2020/02/29, 12:52:53] Michael Beukman: Good catch. I can't find a way to add that to the current sprint though

[2020/02/29, 12:54:59] Guy Axelrod: Damn. So what do you reckon we use?

[2020/02/29, 12:55:40] Michael Beukman: This is maybe just because I butchered it, but I would prefer a relational database.

[2020/02/29, 12:56:19] Michael Beukman: So what we need is :
server language
database
a way to trigger notifications on the android app
?

[2020/02/29, 12:58:38] Michael Beukman: one way is: LAMP, but I'm not sure how easy it is to trigger notifications n android (thabo did manage it though, so we could copy/paste)

[2020/02/29, 12:58:52] Michael Beukman: Another is:
firebase and node

[2020/02/29, 13:00:06] Michael Beukman: I would be keen to try node, just because I haven't yet. I think if we think properly, we can make the firebase db work

[2020/02/29, 13:00:49] Guy Axelrod: Does firebase not offer mysql dbs?

[2020/02/29, 13:01:41] Guy Axelrod: Yeah, it seems firebase is good for that kind of stuff

[2020/02/29, 13:01:51] Michael Beukman: i dont think so, but i might be wrong

[2020/02/29, 13:03:58] Michael Beukman: https://www.youtube.com/watch?v=sSDHdWrSqLY

[2020/02/29, 13:06:04] Michael Beukman: not free though

[2020/02/29, 13:08:34] Michael Beukman: What do you think? 
Do we do firebase and node?

[2020/02/29, 13:28:18] Guy Axelrod: It's up to you bro. Does look cool

[2020/02/29, 13:30:39] Michael Beukman: ok cool. let's do it. But then can someone help design the DB, because I'll break 
it xD

[2020/02/29, 13:34:04] Guy Axelrod: Yeah, sure xD

‎[2020/02/29, 14:16:23] Michael Beukman: ‎<attached: 00000151-PHOTO-2020-02-29-14-16-22.jpg>

[2020/02/29, 14:31:28] Guy Axelrod: Yeah, looks perfect

[2020/02/29, 15:10:41] Matthew: seems good

[2020/02/29, 15:55:17] Michael Beukman: ok. let me start setting that up. Will you please give me some sort of interface 
that you would need from the backend.

Should we also maybe do sign in with google? Will be much easier login I think

[2020/02/29, 16:25:18] Michael Beukman: How should we do coverage with front/backend? I just copied the node stuff from 
the initial commits, and it overwrites the android coverage

[2020/02/29, 17:08:01] Matthew: found a few videos to do the app sign in with google so I should be able to. Not sure how 
that looks like for your side at current.

[2020/02/29, 17:10:37] Michael Beukman: I added you to the firebase project. I think everything should just work

[2020/02/29, 17:10:57] Matthew: Okay, thank you Michael

[2020/02/29, 17:11:13] Michael Beukman: Sweet

[2020/02/29, 17:16:04] Guy Axelrod: I guess for now just:
senfFile
receiveFile
And pushing notifications for when a file is received

[2020/02/29, 17:19:13] Guy Axelrod: But if we also gonna implement the accept request to view stuff, we're probably gonna need one more relation in the DB?

[2020/02/29, 17:20:57] Michael Beukman: true that. what would be the best way to add it?

‎[2020/02/29, 17:31:33] Guy Axelrod: ‎image omitted

[2020/02/29, 17:33:27] Guy Axelrod: Where the fk in agreements is the UserID for the person who is given permission by the unique user associated with the file

[2020/02/29, 17:34:03] Guy Axelrod: Don't know though, seems like a bit of a mess xD

[2020/02/29, 18:08:05] Michael Beukman: Probably not too bad. I'm not sure if there's a better idea



## 2020/03/01

|               | Did yesterday | Will do Today | Problems            |
| ------------- | ------------- | ------------- | ------------- |
| Michael       | Backend Planning | Backend Setup |  |
| Guy           |  Fronted planning |  Fronted setup||
| Matthew       | Login planning |  Login Setup | |                      |



[2020/03/01, 10:54:16] Michael Beukman: How much planning/uml stuff should we do before actually coding?

[2020/03/01, 11:00:30] Matthew: I don’t think a huge amount since I’m sprint the user can change what they want for certain pieces. I remember Richard saying that during that one lab - that the clients can change their wants or that you didn’t vision what they wanted necessarily but rather something different. So it might be more useful to have a general vague outline for now rather than specifics sorted

[2020/03/01, 11:02:25] Matthew: So at current the user stories for login sign up, sending and notifying if I remember correctly are the main pieces. So as long as we have that, then the general pieces that are not in this backlog can be put on but left vague - like how we will encrypt, storing encrypted only documents, showing who exactly is requesting.

[2020/03/01, 11:03:23] Matthew: But I also believe we need to assign priority along with estimated work time or is it the estimated difficulty for the given tasks we know about.

[2020/03/01, 11:09:42] Michael Beukman: ok. I'll get started with the backend functions

[2020/03/01, 17:48:43] Matthew: Quick question, since tomorrow we are giving evidence of our 
1: Break up of user stories
2: delegation of work for current sprint
3: current sprint backlog 
4: GitHub, taïga and code coverage(overalls)
5: minutes for the meeting
Don’t we also need evidence for the daily scrum, so I’m guessing since WhatsApp is okay we can use that but how do we present it. Screen shots? Or just copy paste of the chat with appropriate parts - delegation, struggling, what we are doing at current or did yesterday ?

[2020/03/01, 17:50:42] Michael Beukman: I'm not sure we should spend too much time on the presentation. Maybe just copy the chat history and highlight the proper parts?
Don't we need to have explicit tasks set on the user stories?

[2020/03/01, 17:51:44] Matthew: No I wasn't thinking on spending too much time on it, just enough to make sure it was clear we did what was required

[2020/03/01, 17:52:24] Michael Beukman: ok cool. probably copy paste is the easiest way

[2020/03/01, 17:53:10] Matthew: Yeah we are meant to have what they consist of as functions. I am not sure as to how explicit it needs to be or if it is left general such as ; create a push notification, accept to share file

[2020/03/01, 17:54:57] Michael Beukman: should we add something to our stories have then?

[2020/03/01, 17:55:00] Matthew: because I checked with 2 groups (Jared and Michael Brewers as well as Chloe and Jesse's) they said that is all they have been up to.

[2020/03/01, 17:57:16] Matthew: From Tristen and Michael Gomez;s group they said that they did 4 & 5 as well as informally 2

[2020/03/01, 17:58:52] Michael Beukman: ok. so that's cool. I'll maybe add some specific tasks to the user stories tomorrow. Anything else we need to do?

[2020/03/01, 18:00:02] Matthew: seems like we are more than organised

[2020/03/01, 18:00:25] Matthew: so I don't think so at current

[2020/03/01, 18:00:45] Michael Beukman: 👍

‎[2020/03/01, 18:04:11] Guy Axelrod: ‎image omitted

[2020/03/01, 18:04:57] Matthew: should be, we dont need to break into tasks just yet it seems.

[2020/03/01, 18:05:19] Michael Beukman: ok cool

[2020/03/01, 18:19:06] Guy Axelrod: When are we doing the meeting tomorrow?

[2020/03/01, 18:21:20] Matthew: not sure, if its just us we can do it together. I don't think we have to meet with Terence 
until the next sprint since we don't have work done

[2020/03/01, 18:21:35] Matthew: but I could be wrong. We could ask Rylan tomorrow

[2020/03/02, 10:01:31] Michael Beukman: Should i copy the whatsapp chat history to github now?

[2020/03/02, 10:03:27] Matthew: yes please
