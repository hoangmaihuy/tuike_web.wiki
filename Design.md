# Tuike Web Design
- [Tuike Web Design](#tuike-web-design)
  - [1. Page Design](#1-page-design)
    - [/index.html](#indexhtml)
    - [/courses](#courses)
    - [/course/{course_id}](#coursecourse_id)
    - [/reviews/post?{course_id=course_id}](#reviewspostcourse_idcourse_id)
    - [/teacher/{teacher_id} (optional)](#teacherteacher_id-optional)

## 1. Page Design

### /index.html
**Use case**: Homepage

**Layout**:
- Top bar: a search bar which haves search input search condition
- Center: should display 10 latest reviews
- Right side: should display some top 10 course tables for 专业课，通选课，公选课，英语课,...

**User behavior**:
- Should load more latest reviews on user's scroll
- If users type in search input, should display suggestion list
- If users click on a course in ranking table, redirect to course detail

### /courses
**Use case**: List courses by filter condition

**Layout**:
- Top bar: should have a filter condition selector
- Center: courses table

**User behavior**:
- Filter condition selector should change on user input, like 选课网.
- Course table can be sort by specified column 

### /course/{course_id}
**Use case**: Course reviews detail

**Layout**:
- Top bar: Sort and add review button
- Center: Display reviews 
- Right side: Display course review score and filter button such as semester, teacher name

**User behavior**:
- Filter reviews if user click on filter button
- Sort reviews if user click on sort
- Update vote if user click like or dislike
- Redirect to post site if user click add review button

### /reviews/post?{course_id=course_id}
**Use case**: User add new review

**Layout**: Form with following fields
1. 课程信息
- 课程名称: input field with suggestion on change
- 授课老师: input field with suggestion on change
- 学期: dropdown button
2. 课程测评: using [rate](https://ant.design/components/rate/)
- 推荐
- 教学
- 课程内容
- 工作量
- 考试/给分
3. 评论
- 标题
- 内容
- 成绩 (optional)

**User behavior**:
- Submit form to server then inform success or fail

### /teacher/{teacher_id} (optional)
**Use cases**: Show reviews about specified teacher and review score