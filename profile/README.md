# Cloud Computing Course — Blog Project & Linux Lab

This repository serves as the main hub for the **Cloud Computing** course assignments. The goal of this project is to guide you through the complete software lifecycle: **design, development, execution in Linux, containerization with Docker, and version control on GitHub**.

---

## Phase 1: Blog Project Minimum Requirements (Go)

No complex frontend or CSS is required; focus on the backend logic. Please implement the following using Go:

* **Lightweight Database:** Instead of storing data in memory (slices), use a lightweight file-based database such as **SQLite** so that posts persist after the application restarts. (You can use a pure-Go driver like `modernc.org/sqlite` to avoid CGO issues).
* **Posts Table (`posts`):** Must include at least the following fields: `id`, `title`, `content`, and `created_at`.
* **Default Admin User & Login:**
  * You do **not** need to create a `users` table in the database. You may define the default admin username and password directly in the code (or read them from `ADMIN_USER` and `ADMIN_PASS` environment variables with default fallbacks).
  * Implement a `/login` route for admin authentication using a simple Session or Cookie.
* **Required Routes:**
  * `GET /`: Displays a list of blog post titles.
  * `GET /post?id=1`: Displays the title and full content of a specific post (return `404 Not Found` if the post does not exist).
  * `GET/POST /admin` (or `/admin/new`): A form to create a new blog post, accessible **only after admin login**.
  * `GET /health`: Returns a simple response such as `OK` (used for health checks).

---

## Phase 2: Execution and Testing in Linux

Compile and run your project from within a Linux terminal (WSL or VM):

1. **Build and Run the Binary:** Compile the Go code inside the Linux terminal and execute the generated binary file.
2. **Test with `curl`:** From another terminal tab, test the application and its endpoints (such as the health check and home page) using `curl`.

---

## Phase 3: Containerization (Docker)

To ensure the application runs on any system without needing Go installed, write a **`Dockerfile`** in the root of your project and run it as a container:

* **Writing the `Dockerfile`:**
  * Use a lightweight base image (such as `golang:alpine` for building, or a multi-stage build with `alpine`).
  * Copy the project files (`go.mod`, `go.sum`, and source code) and build the binary.
  * Expose the port (e.g., `EXPOSE 8080`) and specify the startup command (`CMD` or `ENTRYPOINT`).
* **Building the Image:** Build your Docker image from the `Dockerfile`.
* **Running the Container:**
  * Map the container port to the host machine (`-p`) and set environment variables (`-e`) such as `PORT`, `ADMIN_USER`, and `ADMIN_PASS`.
  * Use a **Volume** or Bind Mount (`-v`) so the SQLite database file is not lost when the container stops or restarts.
* **Health Check:** Verify that the container is running with `docker ps`, and test the health endpoint with `curl`.

---

## Phase 4: Submission (Mandatory on GitHub)

* The entire project **must be hosted on GitHub** (create a Public repository inside this organization or submit your repository link).
* **Required Files in the Repository:**
  * Project source code (`main.go`, `go.mod`, `go.sum`, and any HTML templates).
  * `Dockerfile` (and `.dockerignore`, if used).
  * A proper `.gitignore` file (so compiled binaries and `.db` database files are not pushed to GitHub).
  * A short `README.md` containing the project description, default admin credentials, Linux build/run instructions, and Docker build/run commands.
* **Screenshot:** Include a screenshot of your terminal (showing the build step, Docker status like `docker ps`, and the `curl` health check output) either in the repository README or alongside your submission.
