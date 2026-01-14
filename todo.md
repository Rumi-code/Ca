# Project TODO

## Phase 1: Database Schema & Planning
- [x] Design and implement users table with auto-generated phone number IDs
- [x] Design and implement contacts/friends table for relationship management
- [x] Design and implement messages table with file attachment support
- [x] Design and implement call history table
- [x] Create database helper functions for all tables

## Phase 2: User Authentication & Profile
- [x] Auto-generate unique phone number ID on first login
- [x] Implement user profile page with avatar upload
- [x] Implement username customization
- [x] Store profile pictures in S3
- [x] Display user's own phone number in profile

## Phase 3: Contact Management
- [x] Implement contact discovery by phone number search
- [x] Implement friend request system (send/accept/reject)
- [x] Display contacts list with online status
- [x] Show pending friend requests

## Phase 4: Real-time Messaging
- [x] Set up WebSocket/Socket.io for real-time communication
- [x] Implement text message sending and receiving
- [x] Implement message history loading
- [x] Add emoji picker integration
- [x] Add GIF search and sharing (using Giphy API or similar)
- [x] Implement file upload to S3 with progress indicator
- [x] Display file attachments (images, documents, videos) in messages
- [x] Show typing indicators
- [x] Show message read receipts
- [x] Real-time message notifications

## Phase 5: Voice & Video Calling
- [x] Implement WebRTC signaling server
- [x] Implement voice calling UI and controls
- [x] Implement video calling UI and controls
- [x] Handle call notifications (incoming/outgoing)
- [x] Store call history in database

## Phase 6: UI & Theming
- [x] Design chat interface with gradient backgrounds
- [x] Implement gradient background selector
- [x] Add smooth animations and transitions
- [x] Responsive design for mobile and desktop
- [x] Polish overall UI/UX

## Phase 7: Testing & Deployment
- [x] Write vitest tests for authentication flow
- [x] Write vitest tests for contact management
- [x] Write vitest tests for message operations
- [x] Write vitest tests for file upload
- [x] Create final checkpoint for deployment

## New Features & Bug Fixes

### Bug Fixes
- [x] Fix Profile page - add back button to return to home
- [x] Fix gradient theme saving - ensure theme persists after profile update

### AI Chatbot
- [x] Create AI chatbot contact that appears in contacts list
- [x] Implement chat interface with AI using LLM integration
- [x] Add AI avatar and special styling for AI messages

### Group Chat
- [x] Design and implement group chat database schema
- [x] Create group creation UI (backend ready)
- [x] Implement group messaging with Socket.io
- [x] Add group member management (add/remove members)
- [ ] Display group chat list and group info (UI pending)

### Message Search
- [x] Implement message search functionality across all conversations
- [x] Add search bar in contacts/chat list
- [x] Filter messages by keyword, date, or contact
- [x] Display search results with context

### Push Notifications
- [x] Request browser notification permissions
- [x] Implement push notifications for new messages
- [x] Implement push notifications for incoming calls
- [x] Add notification settings in profile

## Current Issues & Requests

### Bug Fixes
- [x] Fix chat background theme not persisting/displaying correctly
- [x] Ensure gradient theme loads on Chat page initialization

### Chatting Features
- [x] Display messages with proper formatting and styling
- [x] Show sender avatars and names in messages
- [x] Implement message timestamps
- [x] Add message status indicators (sent, delivered, read)
- [x] Improve message input UI and layout
- [x] Auto-scroll to latest messages

### Calling Features
- [x] Complete calling UI with video preview
- [x] Add screen sharing functionality
- [x] Implement screen sharing toggle button
- [x] Add call duration timer
- [x] Improve call controls layout (mute, speaker, end call)
- [x] Show remote participant screen share
- [x] Handle screen sharing permission requests

## Bug Fixes - Round 2

- [x] Fix "Start Chatting" button on home page to navigate to contacts
- [x] Fix "Make Calls" button on home page to navigate to contacts

## UI Customization

- [x] Change home page gradient from purple-pink-blue to green-blue
