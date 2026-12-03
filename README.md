# Exno.7-Develop a prompt-based application tailored to their personal needs, fostering creativity and practical problem-solving skills while leveraging the capabilities of large language models.

# Register no: 212225230158
# Aim: 
To develop a prompt-based application using ChatGPT that organizes daily tasks, schedules reminders, provides wellness suggestions, and answers general queries. This experiment demonstrates the progression from simple to advanced prompt design while leveraging large language models for practical problem-solving.

# AI Tools Required: 
ChatGPT (Large Language Model)

Python 3.x (optional for prototype implementation)

Command Line Interface / Simple UI

Internet Connection

## Explanation:
In this experiment, a Personal Productivity Assistant is designed using prompt engineering techniques.

The assistant is capable of:

Managing daily tasks

Scheduling reminders

Suggesting wellness tips

Answering general queries

Adapting to user preferences over time

The core prompt used:
Prompt:
```
"Design a personal productivity assistant that can help manage daily tasks,
schedule reminders, suggest wellness tips, and answer general queries.
The assistant should interact using natural language and be adaptable to the user’s changing preferences over time."
```
## Procedure:

## Step 1: Define Core Requirements

The assistant must:

Accept natural language inputs

Understand time-based scheduling

Organize tasks by priority

Suggest wellness improvements

Provide interactive responses

## Step 2: Construct Prompt Designs
Basic Prompt

"Create a daily task manager assistant."

Improved Prompt

"Create a productivity assistant that manages tasks, schedules reminders, and suggests wellness advice."

Advanced Structured Prompt

"Design a personal productivity assistant that:

Accepts tasks in natural language.

Organizes them by priority and deadline.

Suggests wellness tips daily.

Adapts recommendations based on user feedback.

Provides summaries of completed and pending tasks."

## Step 3: Simulate Natural Interaction

Example User Inputs:

"Remind me to submit my assignment at 8 PM."

"I feel tired today."

"What tasks are pending?"

The assistant responds accordingly using contextual understanding.

## Step 4: Adaptation Through Feedback

If user says:

"I prefer studying at night."

"Don’t suggest gym workouts."

The assistant modifies its future recommendations accordingly.

## Step 5: Basic Memory Simulation

Using Python dictionary:

user_preferences = {
    "preferred_study_time": "Night",
    "wellness_preference": "Light exercises"
}

This allows simulated personalization.

## Expected Output:
Personal Productivity Assistant Features
**1. Daily Task Manager**

Accept tasks using natural language
Example: "Remind me to call mom at 6 PM."

Categorize tasks by priority and deadline

Provide daily summary of tasks

Show pending and completed items

**2. Smart Scheduler**

Detect overlapping appointments

Suggest free time slots

Automatically set reminders

Understand time expressions like "tomorrow evening"

**3. Wellness Tips Generator**

Suggest hydration reminders

Recommend exercise or stretching

Suggest screen breaks

Adapt tips based on user habits

**4. General Query Support**

Answer productivity-related questions

Provide study tips

Suggest time-management strategies

## Overview:
<img width="319" height="497" alt="image" src="https://github.com/user-attachments/assets/14d987c9-a5fb-4f28-bd6c-8413404c771f" />


# Result: 
The system architecture for the Prompt-Based Personal Productivity Assistant was successfully designed and implemented. The architecture clearly defines the interaction between the user interface, application logic, LLM processing module, memory storage, and output generation components. The system effectively processes user prompts, formats structured requests, communicates with the AI model, and generates intelligent responses. It also maintains user preferences and task history to provide adaptive and personalized outputs. The overall integration demonstrates smooth data flow, modular structure, and successful execution of prompt-based automation using AI tools.
