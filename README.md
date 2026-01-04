# 🚀 MazeIt

> **Made by Kolli Veerendra Shanmukh**

An advanced interactive web application that visualizes various pathfinding algorithms in real-time. Built with modern web technologies, this platform showcases cutting-edge frontend development skills while providing an educational and engaging experience for algorithm visualization.

## ✨ Features Showcase

### 🧠 **Advanced Algorithm Suite**
- **6 Pathfinding Algorithms**: Dijkstra, A*, BFS, DFS, Greedy Best-First Search, Bidirectional Search
- **Real-time Performance Metrics**: Path length, nodes explored, time taken, efficiency percentage
- **Side-by-side Algorithm Comparison**: Compare two algorithms simultaneously
- **Interactive Speed Control**: Tortoise 🐢, Rabbit 🐰, Cheetah 🐆 speed modes

### 🎨 **Modern UI/UX Design**
- **Advanced Landing Animation**: Particle effects, parallax mouse tracking, 3D transforms
- **Responsive Design**: Optimized for all screen sizes
- **Smooth Animations**: CSS keyframes, transitions, and micro-interactions
- **Dark Theme**: Professional dark mode with gradient accents

### 🛠️ **Interactive Features**
- **Custom Maze Builder**: Draw walls, set start/end points with mouse
- **Grid Size Selection**: Small, Medium, Large, or Custom grid sizes
- **Action History**: Undo, Clear, Reset functionality
- **Performance Optimization**: Memoized components, efficient rendering

### 🏗️ **Technical Excellence**
- **Modern Tech Stack**: React 18, TypeScript, Tailwind CSS, Vite
- **Performance Optimized**: Reduced grid size, optimized animations, efficient state management
- **Type Safety**: Full TypeScript implementation
- **Modular Architecture**: Clean component structure with custom hooks

## 🎯 **Key Highlights**

### **Frontend Skills Demonstrated**
- **Advanced CSS**: Custom animations, gradients, transforms, backdrop filters
- **React Optimization**: Memoization, custom hooks, context API
- **Interactive Design**: Mouse tracking, particle systems, 3D effects
- **Performance**: Optimized rendering, efficient state updates
- **Responsive Design**: Mobile-first approach with breakpoint optimization

### **Algorithm Visualization**
- **Real-time Animation**: Step-by-step algorithm exploration
- **Performance Metrics**: Comprehensive algorithm analysis
- **Multiple Algorithms**: Diverse pathfinding strategies
- **Educational Value**: Visual learning for algorithm concepts

## 🚀 **Getting Started**

### **Prerequisites**
- Node.js (v16 or higher)
- npm or yarn package manager

### **Installation**
```bash
# Clone the repository
git clone <repository-url>
cd mazeit

# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

### **Usage**
1. **Select Algorithm**: Choose from 6 different pathfinding algorithms
2. **Set Speed**: Choose between Tortoise (slow), Rabbit (medium), or Cheetah (fast)
3. **Create Maze**: Use maze generation or draw custom obstacles
4. **Run Visualization**: Watch algorithms explore the grid in real-time
5. **Compare Algorithms**: Use the comparison feature to see differences
6. **Analyze Performance**: View detailed metrics and efficiency data

## 🛠️ **Technical Architecture**

### **Core Technologies**
- **React 18**: Latest React features with concurrent rendering
- **TypeScript**: Full type safety and better development experience
- **Tailwind CSS**: Utility-first CSS framework for rapid UI development
- **Vite**: Fast build tool and development server

### **Key Components**
- **PathfindingProvider**: Global state management for algorithm data
- **Grid Component**: Optimized grid rendering with memoization
- **Animation System**: Custom animation utilities for smooth transitions
- **Performance Metrics**: Real-time algorithm analysis and reporting

### **Performance Optimizations**
- **Grid Size**: Optimized to 25x35 for better performance
- **Component Memoization**: React.memo for expensive components
- **Efficient Animations**: Reduced CSS transitions and optimized timing
- **State Management**: Optimized context usage and state updates

## 📊 **Algorithm Performance**

The application provides detailed performance metrics for each algorithm:

- **Path Length**: Number of steps in the optimal path
- **Nodes Explored**: Total nodes visited during search
- **Time Taken**: Execution time in milliseconds
- **Efficiency**: Path length to nodes explored ratio
- **Real-time Comparison**: Side-by-side algorithm analysis

## 🎨 **Design Philosophy**

### **User Experience**
- **Intuitive Interface**: Easy-to-use controls and clear visual feedback
- **Educational Value**: Visual learning for algorithm concepts
- **Performance Focus**: Smooth animations and responsive interactions
- **Accessibility**: Keyboard navigation and screen reader support

### **Visual Design**
- **Modern Aesthetics**: Clean, professional dark theme
- **Smooth Animations**: CSS keyframes and transitions
- **Interactive Elements**: Hover effects and micro-interactions
- **Responsive Layout**: Optimized for all device sizes

## 🔧 **Development**

### **Project Structure**
```
src/
├── components/          # React components
├── context/            # React context providers
├── hooks/              # Custom React hooks
├── lib/                # Algorithm implementations
├── utils/              # Utility functions
└── types.ts           # TypeScript type definitions
```

### **Key Features Implementation**
- **Algorithm Visualization**: Custom animation system with timing control
- **Performance Metrics**: Real-time calculation and display
- **Grid Management**: Efficient grid operations and state management
- **User Interactions**: Mouse events, keyboard shortcuts, touch support

## 📈 **Performance Benchmarks**

### **Optimization Results**
- **Grid Rendering**: 54% reduction in tile count (875 vs 1,911)
- **Animation Speed**: 37-50% faster animation timing
- **Memory Usage**: Reduced history buffer and optimized components
- **Load Time**: Faster initial render with optimized assets

## 🤝 **Contributing**

This project demonstrates advanced frontend development skills including:
- Modern React patterns and best practices
- Advanced CSS animations and effects
- Performance optimization techniques
- TypeScript implementation
- Responsive design principles

## 📄 **License**

This project is open source and available under the MIT License.

---

**Built with 💻 and 🐛 by Kolli Veerendra Shanmukh**

*If you like this, blame Shanmukh Kolli; else blame your internet.*

## 🚀 Features

### Core Functionality
- **Multiple Pathfinding Algorithms**: Dijkstra, A*, BFS, DFS, Greedy Best-First Search, and Bidirectional Search
- **Maze Generation**: Binary Tree and Recursive Division algorithms
- **Real-time Visualization**: Watch algorithms explore the grid step by step
- **Speed Control**: Adjust visualization speed (Slow, Medium, Fast)

### New Interactive Features
- **Custom Maze Drawing**: Draw walls and obstacles by clicking and dragging
- **Start/End Point Placement**: Click to set custom start (green) and end (red) points
- **Drawing Modes**: Switch between Wall, Start, and End point placement modes
- **Action Buttons**: Clear, Reset, and Undo functionality for user actions
- **Performance Metrics**: Real-time display of algorithm performance including:
  - Path length
  - Total steps taken
  - Nodes explored
  - Time taken
  - Algorithm efficiency percentage

### User Experience
- **Landing Animation**: Eye-catching intro animation showcasing key features
- **Smooth Animations**: CSS transitions and hover effects throughout the interface
- **Responsive Design**: Works on desktop and mobile devices
- **History System**: Undo functionality with up to 50 state history
- **Visual Feedback**: Clear visual indicators for different tile states

## 🎮 How to Use

1. **Choose an Algorithm**: Select from the dropdown menu
2. **Set Speed**: Choose visualization speed
3. **Create Your Maze**:
   - Use the drawing mode buttons to switch between Wall, Start, and End modes
   - Click and drag to draw walls
   - Click to place start (green) and end (red) points
4. **Generate Mazes**: Use the maze dropdown to generate predefined mazes
5. **Run Visualization**: Click the play button to start the algorithm
6. **View Metrics**: Check the performance metrics panel for algorithm statistics
7. **Manage Your Work**: Use Clear, Reset, and Undo buttons to manage your grid

## 🛠️ Technical Details

### Algorithms Implemented
- **Dijkstra**: Guaranteed shortest path, explores all directions equally
- **A* (A-Star)**: Uses heuristic to guide search toward goal
- **Breadth-First Search (BFS)**: Explores level by level
- **Depth-First Search (DFS)**: Explores as far as possible along each branch
- **Greedy Best-First Search**: Always moves toward the goal using heuristic
- **Bidirectional Search**: Searches from both start and end simultaneously

### Technologies Used
- React 18 with TypeScript
- Vite for build tooling
- Tailwind CSS for styling
- React Icons for UI icons
- Custom animation system

## 🎨 Visual Design

- **Dark Theme**: Modern dark interface with blue accents
- **Color Coding**:
  - Green: Start point and final path
  - Red: End point
  - Cyan: Explored nodes
  - Gray: Walls
  - White: Empty spaces
- **Smooth Transitions**: All interactions have smooth animations
- **Responsive Layout**: Adapts to different screen sizes

## 🚀 Getting Started

1. Clone the repository
2. Install dependencies: `npm install`
3. Start development server: `npm run dev`
4. Open your browser to the local development URL

## 📊 Performance Features

The application tracks and displays:
- **Path Length**: Number of steps in the final path
- **Nodes Explored**: Total number of nodes visited by the algorithm
- **Time Taken**: Execution time in milliseconds
- **Efficiency**: Percentage of explored nodes that are part of the final path
- **Total Steps**: Combined exploration and path steps

This helps users understand the trade-offs between different algorithms and their performance characteristics.
