# Intro
I would like to start by thanking **Mike Douglas** who is the creator of the **Story Writer** utility which can be found [on this page](http://jztemple.tripod.com/backswing/files.htm#8). This program helped me better understand the story format so that I can better explain it here.

# Story Structure
In order to understand stories you need to understand their structure. This includes two main parts; the title of the file and the contents of it. As out example we ill be using the story titled `FFMNSFxxWhat a Girl Wants.txt`.

## Title
Each story file name is split into two main parts which tell a lot about the story that is included. The first being the description of the criteria needed for the story. This consists of a string of 8 characters each with their own meaning. Below we will go over the 8 categories as well as their symbols in the order they would appear.

### Story Style
| Type      | Character |
|-----------|-----------|
| Adventure | A         |
| Comedy    | C         |
| Family    | F         |
| Golf      | G         |
| Horror    | H         |
| Life      | L         |
| Mystery   | M         |
| Pets      | P         |
| Romance   | R         |
| Sci-Fi    | S         |

### Character 1 Gender
| Gender               | Character |
|----------------------|-----------|
| Male                 | M         |
| Female               | F         |
| Same as Opponent     | S         |
| Opposite of Opponent | O         |
| Don't Care           | x         |

### Character 1 Relationship Status
| Relationship Status    | Character |
|------------------------|-----------|
| Married                | M         |
| Single                 | S         |
| Not Married (Engaged?) | N         |
| Divorced               | D         |
| Widowed                | W         |
| Don't Care             | x         |

### Character 1 Personality
| Personality    | Character |
|----------------|-----------|
| Outgoing       | O         |
| Shy            | S         |
| Active         | A         |
| Lazy           | L         |
| Playful        | P         |
| Boring/Serious | B         |
| Nice           | N         |
| Grouchy        | G         |
| Neat           | T         |
| Messy          | M         |
| Don't Care     | x         |

### Character Ages
| Personality         | Character |
|---------------------|-----------|
| Character 1 Older   | O         |
| Character 2 Older   | Y         |
| Same Age Characters | S         |
| Don't Care          | x         |

### Character 2 Gender
_See **Character 1 Gender**_

### Character 2 Relationship Status
_See **Character 1 Relationship Status**_

### Character 2 Personality
_See **Character 1 Personality**_

### Story Title
This is the title of the story which appears on the file name as well as on the first line of the story text in the file.

## Decoding a Title
Using the information above and what we know from the title of `FFMNSFxxWhat a Girl Wants.txt`, we can decode the story as follows:
| Catagory                        | Character/String  | Meaning             |
|---------------------------------|-------------------|---------------------|
| Story Style                     | F                 | Family              |
| Character 1 Gender              | F                 | Female              |
| Character 1 Relationship Status | M                 | Married             |
| Character 1 Personality         | N                 | Nice                |
| Character Ages                  | S                 | Same Age Characters |
| Character 2 Gender              | F                 | Female              |
| Character 2 Relationship Status | x                 | Don't Care          |
| Character 2 Personality         | x                 | Don't Care          |
| Story Title                     | What a Girl Wants | N/A                 |

## Story Text
The text of a story is split into multiple parts each containing a statement, a correct response, and anywhere from 1 to 4 incorrect responses. These are all standard text statements with the only exception being the key word **PARTNER** which inserts the name of the partner of the golfer who initiates this story in-game.

**NOTE** if you try to save a blank story in the **Story Writer** utility, a dialog pops up saying:

```Your story lines are incomplete. You need to have at least 4 statements, with at least 2 correct responses```

Below is and example of the story text for `FFMNSFxxWhat a Girl Wants.txt`. Note the formatting used, mainly how the correct response and the susuqent incorrect responses are one space in on each new line after their original statement.

```
 What a Girl Wants

My little girl is growing up, PARTNER.
 It seems like only yesterday she was learning to walk, PARTNER.
 We're too old to worry about things like that.
  
All my daughter seems to think about is boys, boys, boys!
 You used to be focused like that, as I remember.
 All I want to think about is golf, golf, golf!
 Hmmm. What do you think of Joe Cool?
 
She's Quick Messaging her friends all night about what the boys did that day.
 PARTNER, I can tell you're very concerned!
 She's sending little sticky-back notes at night?
 Don't talk to me about computers on a beautiful day like this.
 
I hope that her next child is a girl, PARTNER!
 Six boys is too much for any mother, PARTNER.
 I hope that my next shot is straight.
```