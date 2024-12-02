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
   Create a `.env` file in the root directory:
   ```env
   VISUAL_CROSSING_API_KEY=your_api_key_here
   REDIS_HOST=localhost
   REDIS_PORT=6379
   ```

### Redis Setup

1. **Using Docker Compose**
   ```bash
   # Start Redis container
   docker-compose up -d redis
   
   # Verify Redis is running
   docker ps
   ```

2. **Redis Configuration**
   ```yaml
   # docker-compose.yml redis configuration
   redis:
     image: redis:latest
     ports:
       - "6379:6379"
     volumes:
       - redis-data:/data
   ```

### Application Setup

1. **Backend Setup**
   ```bash
   # Build application
   ./gradlew build
   
   # Run tests
   ./gradlew test
   
   # Start application
   ./gradlew bootRun
   ```

2. **Frontend Setup**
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

## Troubleshooting Guide

### Common Issues

1. **Redis Connection Issues**
   ```bash
   # Check Redis status
   docker ps | grep redis
   
   # Redis CLI connection test
   docker exec -it redis redis-cli ping
   ```

2. **Gradle Build Failures**
   ```bash
   # Clean and rebuild
   ./gradlew clean build
   
   # Check dependencies
   ./gradlew dependencies
   ```

3. **Node.js/NPM Issues**
   ```bash
   # Clear NPM cache
   npm cache clean --force
   
   # Reinstall dependencies
   rm -rf node_modules
   npm install
   ```