# Document your edge case here
- To get marks for this section you will need to explain to your tutor:
1) The edge case you identified
I identified the edge case where the database contains no students when the `/stats` endpoint is called. If there are no students, attempting to calculate the average, minimum, or maximum marks would result in division by zero or errors from `min()`/`max()` on an empty list.

2) How you have accounted for this in your implementation
In the `GET /stats` implementation, I check if the list of students is empty. If it is, I return a default response with all statistics (count, average, min, max) set to 0. This gracefully handles the empty state without throwing a server error.