# Development Setup Guide

## Local Environment Setup

### Prerequisites Installation
1. **Java Development Kit (JDK) 21**
   ```bash
   # For macOS using Homebrew
   brew install openjdk@21
   
   # For Ubuntu/Debian
   sudo apt-get install openjdk-21-jdk
   ```

2. **Node.js v22.9.0**
   ```bash
   # Using nvm (recommended)
   nvm install 22.9.0
   nvm use 22.9.0
   ```

3. **Docker**
   ```bash
   # For macOS
   brew install docker
   
   # For Ubuntu
   sudo apt-get install docker-ce docker-ce-cli containerd.io
   ```

4. **Gradle 8.x**
   ```bash
   # For macOS
   brew install gradle
   
   # For Ubuntu
   sudo apt-get install gradle
   ```

### Environment Configuration

1. **Clone Repository**
   ```bash
   git clone git@github.com:your-username/weather-bridge.git
   cd weather-bridge
   ```

2. **Environment Variables**
   Setup Environment Variables in your IDE
   ```env
   VISUAL_CROSSING_API_KEY=your_api_key_here
   ```

### Application Setup

1. **Redis Setup**
   ```bash
   # Start Redis container
   docker-compose up -d

   # Verify Redis is running
   docker ps
   ```

2. **Backend Setup**
   ```bash
   # Build application
   ./gradlew build
   
   # Run tests
   ./gradlew test
   
   # Start application
   ./gradlew bootRun
   ```

3. **Frontend Setup**
   ```bash
   # Navigate to frontend directory
   cd frontend
   
   # Install dependencies
   npm install
   
   # Start development server
   npm run dev
   ```

## Development Tools Configuration

### IDE Setup (IntelliJ IDEA)
1. Install Spring Boot and Java plugins
2. Configure Java 21 as project SDK
3. Enable annotation processing
4. Install recommended plugins:
   - Lombok
   - Spring Boot Assistant
   - Docker
   - Redis

### Git Configuration
```bash
# Configure Git user
git config user.name "Your Name"
git config user.email "your.email@example.com"

# Setup Git hooks
cp pre-commit.sample .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
```