# Frontend Technical Stack

## Core Technologies

### React Setup
- Using Vite as build tool
- React 18+ with hooks
- TypeScript for type safety

## Project Structure
```
frontend/
├── src/
│   ├── components/
│   │   ├── common/
│   │   ├── layout/
│   │   └── weather/
│   ├── hooks/
│   ├── services/
│   ├── types/
│   ├── utils/
│   └── App.tsx
├── public/
├── vite.config.ts
└── package.json
```

## Component Implementation

### Weather Search Component
```typescript
import React, { useState } from 'react';
import { useWeatherData } from '../hooks/useWeatherData';

export const WeatherSearch: React.FC = () => {
    const [location, setLocation] = useState('');
    const { data, loading, error } = useWeatherData(location);

    return (
        <div className="weather-search">
            <input 
                type="text"
                value={location}
                onChange={(e) => setLocation(e.target.value)}
                placeholder="Enter location"
            />
            {loading && <div>Loading...</div>}
            {error && <div>Error: {error}</div>}
            {data && <WeatherDisplay data={data} />}
        </div>
    );
};
```

### Custom Hooks
```typescript
import { useState, useEffect } from 'react';
import { WeatherService } from '../services/WeatherService';

export const useWeatherData = (location: string) => {
    const [data, setData] = useState(null);
    const [loading, setLoading] = useState(false);
    const [error, setError] = useState(null);

    useEffect(() => {
        if (!location) return;

        const fetchData = async () => {
            setLoading(true);
            try {
                const response = await WeatherService.getWeather(location);
                setData(response);
            } catch (err) {
                setError(err.message);
            } finally {
                setLoading(false);
            }
        };

        fetchData();
    }, [location]);

    return { data, loading, error };
};
```

## API Integration

### Weather Service
```typescript
export class WeatherService {
    private static readonly API_URL = 'http://localhost:8080/api';

    static async getWeather(location: string): Promise<WeatherData> {
        try {
            const response = await fetch(`${this.API_URL}/weather/${location}`);
            if (!response.ok) {
                throw new Error('Weather data fetch failed');
            }
            return await response.json();
        } catch (error) {
            throw new Error(`Error fetching weather data: ${error.message}`);
        }
    }
}
```

## State Management

### Types
```typescript
interface WeatherData {
    location: string;
    temperature: number;
    humidity: number;
    description: string;
    timestamp: string;
}

interface WeatherState {
    data: WeatherData | null;
    loading: boolean;
    error: string | null;
}
```

## Styling

### Tailwind Configuration
```javascript
// tailwind.config.js
module.exports = {
    content: ['./src/**/*.{js,jsx,ts,tsx}'],
    theme: {
        extend: {
            colors: {
                primary: '#1a73e8',
                secondary: '#5f6368',
            },
        },
    },
    plugins: [],
};
```

## Testing Setup

### Test Configuration
```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config';

export default defineConfig({
    test: {
        environment: 'jsdom',
        setupFiles: ['./src/setupTests.ts'],
        globals: true,
    },
});
```

### Component Testing
```typescript
import { render, screen } from '@testing-library/react';
import { WeatherSearch } from './WeatherSearch';

describe('WeatherSearch', () => {
    it('renders search input', () => {
        render(<WeatherSearch />);
        expect(screen.getByPlaceholderText('Enter location')).toBeInTheDocument();
    });
});
```

## Build and Optimization

### Vite Configuration
```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
    plugins: [react()],
    build: {
        minify: 'terser',
        rollupOptions: {
            output: {
                manualChunks: {
                    vendor: ['react', 'react-dom'],
                },
            },
        },
    },
});
```

## Performance Monitoring

### Web Vitals Implementation
```typescript
import { ReportHandler } from 'web-vitals';

const reportWebVitals = (onPerfEntry?: ReportHandler) => {
    if (onPerfEntry && onPerfEntry instanceof Function) {
        import('web-vitals').then(({ getCLS, getFID, getFCP, getLCP, getTTFB }) => {
            getCLS(onPerfEntry);
            getFID(onPerfEntry);
            getFCP(onPerfEntry);
            getLCP(onPerfEntry);
            getTTFB(onPerfEntry);
        });
    }
};

export default reportWebVitals;
```