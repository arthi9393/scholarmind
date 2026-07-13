# Requirements — ScholarMind

## Problem Statement
Students reading multiple research papers/articles struggle to track 
what they've read, remember key points, and quickly get answers about 
a paper without re-reading it. ScholarMind is an AI-powered research 
companion that lets students upload papers, organize them, and ask 
questions directly to get accurate, cited answers.

## Target Users
- AI/ML students and researchers who read papers regularly
- Anyone studying technical material who wants faster comprehension

## Functional Requirements
- User can sign up and log in securely
- User can upload a paper (PDF) or add one via arXiv link
- User can organize papers into folders and tags (create/edit/delete)
- System automatically fetches paper metadata (title, authors, abstract) 
  from the arXiv API
- User can ask questions about a specific paper and get an AI-generated 
  answer with reference to the relevant section
- User can get an auto-generated summary of a paper
- User can get an auto-generated quiz (3-5 questions) to test understanding
- User can view their reading history/progress

## Non-Functional Requirements
- API response time under 300ms for non-AI endpoints
- AI question-answering response under 5 seconds
- Passwords stored securely (hashed, never plain text)
- System should handle at least 10 concurrent users without failure

## Out of Scope (v1)
- Mobile app (web only for now)
- Real-time collaboration between multiple users on one paper
- Support for non-English papers