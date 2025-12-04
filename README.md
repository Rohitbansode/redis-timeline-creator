# Django Video Sharing Platform with Celery/Redis Timeline

This project implements a scalable video sharing platform using Django, Celery, and Redis to handle asynchronous timeline generation.

## 🧱 Architecture Components

| Component | Role | Data Flow | 
| :--- | :--- | :--- | 
| **Django (Web)** | Handles user authentication, video uploads, and serves the frontend. | Receives requests and queries the fast `FeedItem` table. | 
| **PostgreSQL/SQLite** | Primary data storage for Users, Videos, and Follows. | Stores relationship data. | 
| **Celery** | Asynchronous Task Queue. | Executes background tasks to build follower timelines. | 
| **Redis (Broker/Backend)** | Celery's message broker and result backend. | Manages the queue of tasks and stores task results. | 
| **Media Storage** | Stores the actual video files (e.g., S3, local filesystem). | The `Video` model points to these files. | 

## 🚀 Timeline Generation (Push Model)

We use a "Push Model" for timeline generation, which is efficient for social apps:

1. **Video Upload:** A user uploads a new video.

2. **Signal Trigger:** After the video is saved to the database (`models.py`), a signal or direct call triggers a Celery task.

3. **Task Queued:** The task `distribute_video_to_followers` is sent to the **Redis broker**.

4. **Celery Execution:** A Celery worker processes the task, identifies all followers of the video uploader, and inserts a new `FeedItem` record (pointing to the new video) into the database for each follower.

5. **Timeline View:** When a user visits their timeline, Django executes a simple and fast query on the `FeedItem` table for that user.

This approach ensures the user's timeline view is lightning-fast because the heavy processing (finding followers, inserting records) is handled asynchronously in the background.

## ⚙️ Setup and Running Instructions

1.  **Dependencies:** Ensure Python, Django, Celery, and Redis are installed.
2.  **Database:** Run `cd video_platform && python manage.py makemigrations core` and `python manage.py migrate`. (This should now work!)
3.  **Celery Worker:** Start the Celery worker process: `celery -A video_platform worker -l info`
4.  **Redis:** Ensure a Redis server is running on localhost:6379.
5.  **Django Server:** Start the web server: `python manage.py runserver`
# redis-timeline-creator
