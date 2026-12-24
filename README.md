# React-Task8
App.jsx

import React, { useState } from "react";
import "./App.css";

function App() {
  const [task, setTask] = useState("");
  const [tasks, setTasks] = useState([
    { id: 1, title: "Complete React assignment", completed: false },
    { id: 2, title: "Prepare for technical interview", completed: true },
    { id: 3, title: "Practice Python programs", completed: false }
  ]);

  const [filter, setFilter] = useState("All");

  // Add a new task
  const addTask = (e) => {
    e.preventDefault();

    if (task.trim() === "") return;

    const newTask = {
      id: Date.now(),
      title: task.trim(),
      completed: false
    };

    setTasks([...tasks, newTask]);
    setTask("");
  };

  // Delete a task
  const deleteTask = (id) => {
    setTasks(tasks.filter((item) => item.id !== id));
  };

  // Mark task as completed
  const toggleTask = (id) => {
    setTasks(
      tasks.map((item) =>
        item.id === id
          ? { ...item, completed: !item.completed }
          : item
      )
    );
  };

  // Calculate task statistics
  const completedCount = tasks.filter(
    (item) => item.completed
  ).length;

  const pendingCount = tasks.length - completedCount;

  const progress =
    tasks.length === 0
      ? 0
      : Math.round((completedCount / tasks.length) * 100);

  // Filter tasks
  const filteredTasks = tasks.filter((item) => {
    if (filter === "Completed") return item.completed;
    if (filter === "Pending") return !item.completed;
    return true;
  });

  return (
    <div className="app">
      <div className="dashboard">

        <header className="header">
          <span className="tag">✦ STAY FOCUSED • GET THINGS DONE</span>
          <h1>TaskFlow</h1>
          <p>Your daily productivity dashboard</p>
        </header>

        {/* Statistics */}
        <div className="stats">

          <div className="stat-card">
            <span>📋</span>
            <h2>{tasks.length}</h2>
            <p>Total Tasks</p>
          </div>

          <div className="stat-card">
            <span>⏳</span>
            <h2>{pendingCount}</h2>
            <p>Pending</p>
          </div>

          <div className="stat-card">
            <span>✅</span>
            <h2>{completedCount}</h2>
            <p>Completed</p>
          </div>

        </div>

        {/* Add Task */}
        <div className="task-card">
          <h2>✨ Add a New Task</h2>
          <p className="subtitle">
            What would you like to accomplish today?
          </p>

          <form onSubmit={addTask}>
            <input
              type="text"
              placeholder="Enter your task..."
              value={task}
              onChange={(e) => setTask(e.target.value)}
            />

            <button type="submit">
              + Add Task
            </button>
          </form>
        </div>

        {/* Task List */}
        <div className="task-card">

          <div className="list-heading">
            <div>
              <h2>📌 My Tasks</h2>
              <p className="subtitle">
                Manage your daily activities
              </p>
            </div>
          </div>

          {/* Filter Buttons */}
          <div className="filters">
            {["All", "Pending", "Completed"].map((item) => (
              <button
                key={item}
                className={filter === item ? "active" : ""}
                onClick={() => setFilter(item)}
              >
                {item}
              </button>
            ))}
          </div>

          {/* Task Items */}
          <div className="task-list">

            {filteredTasks.length === 0 ? (
              <div className="empty">
                <span>📭</span>
                <p>No tasks found!</p>
              </div>
            ) : (
              filteredTasks.map((item) => (
                <div
                  className={`task-item ${
                    item.completed ? "completed" : ""
                  }`}
                  key={item.id}
                >

                  <div className="task-details">
                    <input
                      type="checkbox"
                      checked={item.completed}
                      onChange={() => toggleTask(item.id)}
                    />

                    <span>{item.title}</span>
                  </div>

                  <button
                    className="delete-btn"
                    onClick={() => deleteTask(item.id)}
                  >
                    🗑
                  </button>

                </div>
              ))
            )}

          </div>

          {/* Progress */}
          <div className="progress-section">
            <div className="progress-heading">
              <span>Overall Progress</span>
              <strong>{progress}%</strong>
            </div>

            <div className="progress">
              <div
                className="progress-fill"
                style={{ width: `${progress}%` }}
              ></div>
            </div>
          </div>

        </div>

        <footer>
          TaskFlow © 2026 | Organize Your Day
        </footer>

      </div>
    </div>
  );
}

export default App;
App.css

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: "Segoe UI", sans-serif;
  background: linear-gradient(135deg, #171c46, #51419a, #9562cb);
  min-height: 100vh;
}

.app {
  min-height: 100vh;
  padding: 35px 15px;
}

.dashboard {
  max-width: 750px;
  margin: auto;
}

.header {
  text-align: center;
  color: white;
  margin-bottom: 30px;
}

.tag {
  display: inline-block;
  padding: 8px 18px;
  background: rgba(255,255,255,0.2);
  border-radius: 25px;
  font-size: 11px;
  letter-spacing: 1px;
  margin-bottom: 15px;
}

.header h1 {
  font-size: 40px;
  margin-bottom: 8px;
}

.header p {
  color: #e5ddff;
}

.stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 15px;
  margin-bottom: 22px;
}

.stat-card {
  background: white;
  padding: 20px;
  border-radius: 16px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.15);
}

.stat-card span {
  font-size: 24px;
}

.stat-card h2 {
  color: #6044b4;
  font-size: 28px;
  margin: 8px 0;
}

.stat-card p {
  color: #999;
  font-size: 13px;
}

.task-card {
  background: white;
  padding: 27px;
  border-radius: 18px;
  margin-bottom: 22px;
  box-shadow: 0 12px 30px rgba(0,0,0,0.15);
}

.task-card h2 {
  color: #30264e;
  font-size: 21px;
}

.subtitle {
  color: #999;
  font-size: 13px;
  margin: 8px 0 20px;
}

form {
  display: flex;
  gap: 10px;
}

form input {
  flex: 1;
  min-width: 0;
  padding: 14px;
  border: 1px solid #ddd6ef;
  border-radius: 10px;
  outline: none;
  font-size: 14px;
}

form input:focus {
  border-color: #8054cb;
  box-shadow: 0 0 0 3px #eee7ff;
}

form button {
  padding: 12px 18px;
  background: linear-gradient(120deg, #6546bd, #9a61d2);
  color: white;
  border: none;
  border-radius: 10px;
  font-weight: bold;
  cursor: pointer;
  transition: 0.3s;
}

form button:hover {
  transform: translateY(-2px);
}

.list-heading {
  margin-bottom: 18px;
}

.filters {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.filters button {
  padding: 9px 16px;
  background: #f2eff9;
  color: #6e5a92;
  border: none;
  border-radius: 20px;
  cursor: pointer;
  font-weight: 600;
}

.filters button.active {
  background: #704bc1;
  color: white;
}

.task-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 15px;
  background: #faf9ff;
  border: 1px solid #eee9f7;
  border-radius: 11px;
  margin-bottom: 12px;
  transition: 0.3s;
}

.task-item:hover {
  border-color: #a88bdb;
}

.task-details {
  display: flex;
  align-items: center;
  gap: 12px;
  min-width: 0;
}

.task-details input {
  width: 18px;
  height: 18px;
  accent-color: #704bc1;
  cursor: pointer;
  flex-shrink: 0;
}

.task-details span {
  color: #403454;
  overflow-wrap: anywhere;
}

.task-item.completed .task-details span {
  text-decoration: line-through;
  color: #aaa;
}

.delete-btn {
  border: none;
  background: #ffecef;
  color: #e04d63;
  padding: 9px 12px;
  border-radius: 8px;
  cursor: pointer;
  flex-shrink: 0;
}

.empty {
  text-align: center;
  background: #faf8ff;
  padding: 30px;
  border-radius: 12px;
  color: #999;
}

.empty span {
  font-size: 30px;
}

.empty p {
  margin-top: 8px;
}

.progress-section {
  margin-top: 25px;
  padding-top: 20px;
  border-top: 1px solid #eee;
}

.progress-heading {
  display: flex;
  justify-content: space-between;
  color: #594778;
  font-size: 14px;
  margin-bottom: 12px;
}

.progress {
  height: 10px;
  background: #eeeaf5;
  border-radius: 20px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #6948bd, #bd72df);
  border-radius: 20px;
  transition: width 0.4s;
}

footer {
  text-align: center;
  color: #e4dcff;
  font-size: 12px;
  margin-top: 25px;
}

@media (max-width: 500px) {
  .stats {
    grid-template-columns: 1fr;
  }

  .task-card {
    padding: 20px;
  }

  form {
    flex-direction: column;
  }

  form button {
    padding: 14px;
  }

  .filters {
    flex-wrap: wrap;
  }
}
