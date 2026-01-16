# Requirements Document

## Introduction

Hệ thống AI Video Avatar Generator là một nền tảng web cho phép người dùng tạo video với avatar AI nói từ ảnh tĩnh và văn bản. Hệ thống sử dụng các dịch vụ online miễn phí/chi phí thấp cho text-to-speech (TTS) và lip sync AI để tạo ra video chân thực mà không yêu cầu máy tính cấu hình cao. Giải pháp này phù hợp cho mục đích cá nhân, marketing, và đào tạo với chi phí tối ưu.

## Glossary

- **System**: Hệ thống AI Video Avatar Generator
- **AI_Video_Avatar_Generator**: Nền tảng web tạo video avatar AI từ ảnh tĩnh và văn bản
- **User**: Người dùng cuối sử dụng hệ thống
- **Avatar**: Hình ảnh hoặc video đại diện của người dùng
- **TTS_Service**: Dịch vụ online chuyển đổi văn bản thành giọng nói (ví dụ: Edge TTS, Google Cloud TTS)
- **Lip_Sync_Service**: Dịch vụ online hoặc Google Colab notebook đồng bộ môi với âm thanh (ví dụ: Replicate API, HuggingFace Inference, Colab với Wav2Lip/SadTalker)
- **Video_Processing_Service**: Dịch vụ online xử lý và render video (ví dụ: FFmpeg trên serverless platform hoặc Colab)
- **Job_Queue**: Hàng đợi xử lý các tác vụ tạo video
- **Storage_Service**: Dịch vụ lưu trữ file online (ví dụ: Cloudflare R2, Supabase Storage, Google Drive)
- **Serverless_Platform**: Nền tảng chạy code serverless (ví dụ: Vercel Functions, Railway, Render)
- **Colab_Runtime**: Google Colab notebook runtime với GPU miễn phí để chạy AI models

## Requirements

### Requirement 1: Upload và quản lý Avatar

**User Story:** Là một người dùng, tôi muốn upload ảnh avatar của mình, để hệ thống có thể tạo video với hình ảnh đó.

#### Acceptance Criteria

1. WHEN a User uploads an image file, THE System SHALL validate the file format (JPEG, PNG, WebP)
2. WHEN a User uploads an image file, THE System SHALL validate the file size does not exceed 10MB
3. WHEN an invalid file is uploaded, THE System SHALL reject the upload and display a descriptive error message
4. WHEN a valid image is uploaded, THE System SHALL store the image in Storage_Service and return a unique identifier
5. WHEN a User views their uploaded avatars, THE System SHALL display thumbnails of all previously uploaded images

### Requirement 2: Nhập và xử lý Text Script

**User Story:** Là một người dùng, tôi muốn nhập văn bản script, để avatar có thể nói nội dung tôi muốn.

#### Acceptance Criteria

1. WHEN a User enters text in the script input field, THE System SHALL accept text up to 5000 characters
2. WHEN the text exceeds 5000 characters, THE System SHALL prevent further input and display a character count warning
3. WHEN a User submits an empty script, THE System SHALL prevent video creation and display an error message
4. WHEN a User submits a script with only whitespace characters, THE System SHALL reject it and display an error message
5. THE System SHALL preserve line breaks and paragraph formatting in the input text

### Requirement 3: Chọn giọng nói và ngôn ngữ

**User Story:** Là một người dùng, tôi muốn chọn giọng nói và ngôn ngữ, để video phù hợp với nhu cầu của tôi.

#### Acceptance Criteria

1. WHEN a User accesses the voice selection interface, THE System SHALL display available voices grouped by language
2. THE System SHALL support at least Vietnamese and English languages
3. WHEN a User selects a voice, THE System SHALL provide a preview audio sample for that voice
4. WHEN a User changes the selected voice, THE System SHALL update the voice configuration for video generation
5. THE System SHALL display voice characteristics (gender, accent, speed) for each available voice

### Requirement 4: Tạo video với TTS và Lip Sync

**User Story:** Là một người dùng, tôi muốn hệ thống tạo video từ ảnh và script của tôi sử dụng các dịch vụ online miễn phí hoặc Google Colab, để có video avatar nói theo nội dung mà không cần máy tính cấu hình cao.

#### Acceptance Criteria

1. WHEN a User submits a video creation request with valid avatar and script, THE System SHALL add the job to Job_Queue
2. WHEN a job is queued, THE System SHALL return a job identifier to the User for tracking
3. WHEN processing a job, THE System SHALL call TTS_Service API to convert the text script to audio using the selected voice
4. WHEN TTS_Service returns audio, THE System SHALL upload the audio and avatar to Storage_Service
5. WHERE Google Colab is configured, THE System SHALL trigger Colab_Runtime to process lip sync using uploaded files
6. WHERE external API is configured, THE System SHALL call Lip_Sync_Service API with the audio and avatar
7. WHEN Lip_Sync_Service or Colab_Runtime completes processing, THE System SHALL retrieve the generated video with synchronized lip movements
8. WHEN lip sync video is retrieved, THE Video_Processing_Service SHALL optimize and encode the final video file
9. WHEN video processing is complete, THE System SHALL store the video in Storage_Service
10. IF any external service call fails, THEN THE System SHALL retry up to 3 times with exponential backoff before marking the job as failed
11. IF Colab_Runtime disconnects during processing, THEN THE System SHALL detect the disconnection and restart the job on a new runtime
12. IF all retries fail, THEN THE System SHALL mark the job as failed and log the error details with service name and error message

### Requirement 5: Theo dõi tiến trình xử lý

**User Story:** Là một người dùng, tôi muốn theo dõi tiến trình tạo video, để biết khi nào video hoàn thành.

#### Acceptance Criteria

1. WHEN a User queries job status with a valid job identifier, THE System SHALL return the current processing stage
2. THE System SHALL support the following job statuses: queued, processing, completed, failed
3. WHEN a job is processing, THE System SHALL provide progress percentage (0-100%)
4. WHEN a job status changes, THE System SHALL update the status in real-time without requiring page refresh
5. WHEN a job fails, THE System SHALL provide a user-friendly error message explaining the failure reason

### Requirement 6: Download và xem video

**User Story:** Là một người dùng, tôi muốn xem và download video đã tạo, để sử dụng cho mục đích của mình.

#### Acceptance Criteria

1. WHEN a video generation job is completed, THE System SHALL provide a preview player for the video
2. WHEN a User clicks the download button, THE System SHALL generate a secure download URL with expiration time
3. WHEN a User accesses a valid download URL, THE System SHALL serve the video file in MP4 format
4. WHEN a download URL expires, THE System SHALL return an error and prompt the User to generate a new URL
5. THE System SHALL allow Users to view a list of all their completed videos with creation timestamps

### Requirement 7: Xử lý lỗi và giới hạn tài nguyên

**User Story:** Là quản trị viên hệ thống, tôi muốn hệ thống xử lý lỗi gracefully và quản lý tài nguyên hiệu quả khi sử dụng các dịch vụ online, để đảm bảo trải nghiệm người dùng tốt và chi phí hợp lý.

#### Acceptance Criteria

1. WHEN the Job_Queue reaches maximum capacity, THE System SHALL reject new job submissions with a "service busy" message
2. WHEN a job processing time exceeds 15 minutes, THE System SHALL timeout the job and mark it as failed
3. WHEN Storage_Service is unavailable, THE System SHALL queue upload requests and retry with exponential backoff up to 5 times
4. WHEN TTS_Service or Lip_Sync_Service returns rate limit error, THE System SHALL wait for the specified retry-after period before retrying
5. WHEN external service API quota is exhausted, THE System SHALL return a user-friendly message indicating temporary service unavailability
6. THE System SHALL log all errors with sufficient context including service name, request parameters, and error response for debugging

### Requirement 8: API và tích hợp

**User Story:** Là một developer, tôi muốn sử dụng API để tích hợp tính năng tạo video vào ứng dụng của mình.

#### Acceptance Criteria

1. THE System SHALL provide a RESTful API with endpoints for avatar upload, job creation, and status checking
2. WHEN an API request is made without authentication, THE System SHALL return a 401 Unauthorized error
3. WHEN an API request is made with valid authentication, THE System SHALL process the request and return appropriate response
4. THE System SHALL return responses in JSON format with consistent structure
5. THE System SHALL provide API documentation with request/response examples and error codes

### Requirement 9: Bảo mật và quyền riêng tư

**User Story:** Là một người dùng, tôi muốn dữ liệu của mình được bảo mật, để thông tin cá nhân và nội dung không bị lộ.

#### Acceptance Criteria

1. WHEN a User uploads an avatar or creates a video, THE System SHALL associate the content with the User's account
2. WHEN a User requests their content, THE System SHALL verify ownership before granting access
3. WHEN a User attempts to access another User's content, THE System SHALL deny access and return a 403 Forbidden error
4. THE System SHALL encrypt all stored files at rest using AES-256 encryption
5. THE System SHALL use HTTPS for all client-server communications

### Requirement 10: Tối ưu chi phí với dịch vụ online miễn phí

**User Story:** Là chủ sở hữu hệ thống, tôi muốn tối ưu chi phí vận hành bằng cách sử dụng các dịch vụ online miễn phí hoặc Google Colab, để duy trì dịch vụ với giá cả hợp lý hoặc hoàn toàn miễn phí.

#### Acceptance Criteria

1. THE System SHALL prioritize free-tier services for TTS (Edge TTS, Coqui TTS) before paid alternatives
2. WHERE Google Colab is available, THE System SHALL use Colab_Runtime with free GPU for lip sync processing
3. WHERE Colab is unavailable, THE System SHALL use free-tier APIs from Replicate or HuggingFace Inference for lip sync
4. WHEN free service quotas are exhausted, THE System SHALL queue jobs and process them when quota resets
5. THE System SHALL use cost-effective storage services with free tiers (Cloudflare R2 10GB free, Supabase 1GB free, Google Drive 15GB free)
6. THE System SHALL compress videos using H.264 codec with optimized bitrate (target 1-2 Mbps) to reduce storage costs
7. THE System SHALL automatically delete temporary files (audio, intermediate videos) after final video is generated
8. THE System SHALL implement caching for frequently used voice samples to reduce API calls
9. WHEN using Colab_Runtime, THE System SHALL keep the runtime alive with periodic heartbeat requests to avoid disconnection

### Requirement 11: Tích hợp Google Colab

**User Story:** Là một developer, tôi muốn tích hợp Google Colab để xử lý lip sync miễn phí, để giảm chi phí vận hành xuống gần như 0 đồng.

#### Acceptance Criteria

1. THE System SHALL provide a Colab notebook template with pre-configured lip sync models (Wav2Lip, SadTalker, or MuseTalk)
2. WHEN the Colab notebook starts, THE System SHALL expose a webhook endpoint for receiving job requests
3. WHEN a job is sent to Colab_Runtime, THE System SHALL include the Storage_Service URLs for avatar and audio files
4. WHEN Colab_Runtime completes processing, THE System SHALL upload the result video to Storage_Service and notify the backend
5. THE System SHALL monitor Colab_Runtime health status every 30 seconds
6. IF Colab_Runtime becomes unresponsive for more than 2 minutes, THEN THE System SHALL mark it as disconnected
7. THE System SHALL provide instructions for users to manually start and connect their own Colab runtime
8. WHERE multiple Colab runtimes are connected, THE System SHALL distribute jobs across available runtimes for load balancing
