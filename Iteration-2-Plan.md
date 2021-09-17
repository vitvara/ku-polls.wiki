# Goal
The poll has an end date.
When the poll is ended, it's can not be voted on.

# Feature
- In the Question class, add an end_date attribute.
- In the Question class, add two methods 
    - `is_published` returns True if current date is on or after question’s publication date
    - `can_vote` returns True if voting is currently allowed for this question

- Show error message when voting is not allowed
- Improve navigation.
    - On polls index page, add “vote” and “results” links for each question.
    - Only show “vote” link for a poll where voting is allowed.
    - On the polls detail page, add a “Back to List of Polls” link so person can go back without voting. You can use -- your choice of text instead of “Back to List of Polls”.
    - On the voting results page, also add a “Back to List of Polls” link.

# Acceptance Criteria
- All hyperlinks must not get an error.
- visitor can answer the polls and the answer will be saved in the database
- Polls must be sorted by creation date.
- When the poll end user can't vote it.
- Have a vote and result button on each polls.
- When the poll is not available user can't vote.