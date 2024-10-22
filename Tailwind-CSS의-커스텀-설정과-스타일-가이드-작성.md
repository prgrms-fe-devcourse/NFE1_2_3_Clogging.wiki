1. Tailwind CSS 커스텀 설정:
먼저 tailwind.config.js 파일을 생성/수정하여 프로젝트에 맞는 커스텀 설정

```typescript
// tailwind.config.ts
import type { Config } from 'tailwindcss'

const config: Config = {
  theme: {
    extend: {
      colors: {
        'primary': '#1a73e8',
        'secondary': '#4285f4',
        'accent': '#fbbc04',
      },
      fontSize: {
        'xs': '0.75rem',
        'sm': '0.875rem',
        'base': '1rem',
        'lg': '1.125rem',
        'xl': '1.25rem',
      },
      spacing: {
        '72': '18rem',
        '84': '21rem',
        '96': '24rem',
      },
      screens: {
        'tablet': '640px',
        'laptop': '1024px',
        'desktop': '1280px',
      },
    },
  },
  variants: {
    extend: {
      backgroundColor: ['active', 'hover'],
      textColor: ['active', 'hover'],
    }
  },
}

export default config
```

2. 스타일 가이드 컴포넌트 설정:
공통 컴포넌트를 위한 스타일 가이드 설정

```typescript
import React from 'react';

// 타입 정의
type ButtonVariant = 'primary' | 'secondary' | 'outline';
type ButtonSize = 'sm' | 'md' | 'lg';
type BadgeVariant = 'default' | 'success' | 'warning' | 'error';

interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: ButtonVariant;
  size?: ButtonSize;
  children: React.ReactNode;
}

interface InputProps extends React.InputHTMLAttributes<HTMLInputElement> {
  error?: boolean;
}

interface CardProps {
  children: React.ReactNode;
  className?: string;
}

interface BadgeProps {
  variant?: BadgeVariant;
  children: React.ReactNode;
}

// 버튼 컴포넌트
export const Button: React.FC<ButtonProps> = ({ 
  variant = 'primary', 
  size = 'md', 
  children, 
  ...props 
}) => {
  const baseStyle = "rounded font-semibold focus:outline-none";
  
  const variants: Record<ButtonVariant, string> = {
    primary: "bg-primary text-white hover:bg-blue-600",
    secondary: "bg-secondary text-white hover:bg-blue-500",
    outline: "border-2 border-primary text-primary hover:bg-primary hover:text-white"
  };
  
  const sizes: Record<ButtonSize, string> = {
    sm: "px-3 py-1 text-sm",
    md: "px-4 py-2",
    lg: "px-6 py-3 text-lg"
  };
  
  return (
    <button 
      className={`${baseStyle} ${variants[variant]} ${sizes[size]}`}
      {...props}
    >
      {children}
    </button>
  );
};

// 입력 필드 컴포넌트
export const Input: React.FC<InputProps> = ({ 
  type = 'text', 
  error, 
  ...props 
}) => {
  return (
    <input
      type={type}
      className={`
        w-full px-4 py-2 rounded border
        focus:outline-none focus:ring-2 focus:ring-primary
        ${error ? 'border-red-500' : 'border-gray-300'}
      `}
      {...props}
    />
  );
};

// 카드 컴포넌트
export const Card: React.FC<CardProps> = ({ 
  children, 
  className = '' 
}) => {
  return (
    <div className={`bg-white rounded-lg shadow-md p-6 ${className}`}>
      {children}
    </div>
  );
};

// 배지 컴포넌트
export const Badge: React.FC<BadgeProps> = ({ 
  variant = 'default', 
  children 
}) => {
  const variants: Record<BadgeVariant, string> = {
    default: 'bg-gray-100 text-gray-800',
    success: 'bg-green-100 text-green-800',
    warning: 'bg-yellow-100 text-yellow-800',
    error: 'bg-red-100 text-red-800'
  };

  return (
    <span className={`inline-block px-2 py-1 text-sm rounded-full ${variants[variant]}`}>
      {children}
    </span>
  );
};
```

3. 스타일 가이드 사용 방법:
```typescript
// MyComponent.tsx
import React from 'react';
import { Button, Input, Card, Badge } from './components/StyleGuide';

interface User {
  email: string;
  status: 'active' | 'inactive';
}

const MyComponent: React.FC = () => {
  const [email, setEmail] = React.useState<string>('');
  const [error, setError] = React.useState<boolean>(false);

  const handleEmailChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    setEmail(e.target.value);
    setError(!e.target.value.includes('@'));
  };

  return (
    <div>
      <Button variant="primary" onClick={() => console.log('Clicked')}>
        기본 버튼
      </Button>
      
      <Input 
        value={email}
        onChange={handleEmailChange}
        error={error}
        placeholder="이메일을 입력하세요"
      />
      
      <Card>
        <h2>카드 제목</h2>
        <p>카드 내용</p>
      </Card>
      
      <Badge variant="success">완료</Badge>
    </div>
  );
};

export default MyComponent;
```