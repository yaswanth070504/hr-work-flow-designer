# HR Workflow Designer

A React-based visual workflow designer for HR processes, built with React Flow. This application allows HR administrators to create, configure, test, and validate internal workflows such as onboarding, leave approval, and document verification.

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ 
- npm or yarn

### Installation

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

The application will be available at `http://localhost:5173` (or the port shown in terminal).

## 📋 Features

### ✅ Core Requirements (All Implemented)

#### 1. Workflow Canvas (React Flow)
- ✅ **Drag-and-drop workflow canvas** with React Flow
- ✅ **5 Custom Node Types**:
  - Start Node (workflow entry point)
  - Task Node (human tasks with assignee)
  - Approval Node (manager/HR approval steps)
  - Automated Step Node (system-triggered actions)
  - End Node (workflow completion)
- ✅ **Canvas Actions**:
  - Drag nodes from sidebar onto canvas
  - Connect nodes with edges
  - Select nodes to edit
  - Delete nodes/edges (via React Flow controls - Delete key)
  - Auto-validate basic constraints

#### 2. Node Editing / Configuration Forms
Each node type has a dedicated form panel that appears when selected:

- ✅ **Start Node**: Title, Optional metadata (key-value pairs as JSON)
- ✅ **Task Node**: Title (required), Description, Assignee, Due date, Custom fields support
- ✅ **Approval Node**: Title, Approver role (dropdown: Manager, HRBP, Director, VP), Auto-approve threshold
- ✅ **Automated Step Node**: Title, Action selection from mock API, Dynamic action parameters (JSON)
- ✅ **End Node**: End message, Summary flag (boolean toggle)

#### 3. Mock API Layer
- ✅ **GET /automations** - Returns list of automated actions with parameters
- ✅ **POST /simulate** - Accepts workflow JSON and returns step-by-step execution results
- ✅ Implemented using Promise-based mocks with realistic delays

#### 4. Workflow Testing / Sandbox Panel
- ✅ **Workflow serialization** - Converts entire workflow graph to JSON
- ✅ **Mock API integration** - Sends workflow to `/simulate` endpoint
- ✅ **Step-by-step execution log** - Displays execution timeline with status icons
- ✅ **Structure validation** - Checks for missing connections, cycles, required fields
- ✅ **Visual feedback** - Color-coded success/error states

#### 5. Architecture
- ✅ **Clean folder structure** - Organized by feature (components, hooks, lib, types)
- ✅ **Separation of concerns** - Canvas logic, node logic, and API logic separated
- ✅ **Custom hooks** - `useWorkflow` hook for workflow state management
- ✅ **Reusable components** - Modular node components, form panels, validation panels
- ✅ **Type safety** - Full TypeScript implementation with interfaces
- ✅ **Extensible design** - Easy to add new node types and form fields

### 🎨 UI Enhancements (Bonus)

- ✅ Modern glassmorphism design with backdrop blur effects
- ✅ Gradient backgrounds and animated elements
- ✅ Smooth transitions and hover effects
- ✅ Enhanced node styling with gradients and shadows
- ✅ Professional color scheme and typography
- ✅ Responsive layout with proper spacing

### 📦 Optional Features (Partially Implemented)

- ✅ **Export/Import workflow as JSON** - Export implemented (Save button downloads JSON)
- ⚠️ **Import** - Not yet implemented (would require file upload)
- ⚠️ **Undo/Redo** - UI buttons present but functionality not connected
- ✅ **Zoom controls** - React Flow built-in controls
- ✅ **Workflow validation errors** - Visual validation panel with error/warning display
- ⚠️ **Mini-map** - React Flow minimap package installed but not integrated
- ⚠️ **Auto-layout** - Not implemented
- ⚠️ **Node templates** - Not implemented

## 🏗️ Architecture

### Folder Structure

```
src/
├── components/
│   ├── forms/              # Node configuration forms
│   │   └── NodeFormPanel.tsx
│   ├── layout/            # Layout components (TopBar, Sidebar, etc.)
│   ├── nodes/             # Custom React Flow node components
│   │   ├── StartNode.tsx
│   │   ├── TaskNode.tsx
│   │   ├── ApprovalNode.tsx
│   │   ├── AutomatedNode.tsx
│   │   └── EndNode.tsx
│   ├── testing/           # Workflow testing panel
│   │   └── WorkflowTestPanel.tsx
│   ├── validation/        # Validation results panel
│   │   └── ValidationPanel.tsx
│   └── workflow/          # Main workflow editor components
│       ├── WorkflowEditor.tsx
│       ├── WorkflowToolbar.tsx
│       └── NodePanel.tsx
├── hooks/
│   └── useWorkflow.ts     # Custom hook for workflow state management
├── lib/
│   ├── mockApi.ts         # Mock API layer
│   └── validation.ts      # Workflow validation logic
└── types/
    └── workflow.ts        # TypeScript type definitions
```

### Key Design Decisions

1. **State Management**: Using React hooks (`useState`, `useCallback`) with a custom `useWorkflow` hook for centralized workflow state management. This keeps the code simple and avoids unnecessary complexity.

2. **Component Architecture**: 
   - Separated node rendering (visual) from node editing (forms)
   - Modular form components that can be easily extended
   - Reusable validation logic

3. **Type Safety**: Full TypeScript implementation ensures type safety across the application, making it easier to maintain and extend.

4. **Mock API**: Promise-based mocks simulate real API behavior with delays, making it easy to replace with real API calls later.

5. **Validation**: Two-tier validation:
   - Real-time validation in the validation panel
   - Simulation-time validation in the mock API

### Extensibility

The architecture is designed to be easily extensible:

- **Adding new node types**: 
  1. Create new node component in `components/nodes/`
  2. Add node type to `workflow.ts` types
  3. Add form rendering logic in `NodeFormPanel.tsx`
  4. Register in `WorkflowEditor.tsx` nodeTypes

- **Adding new form fields**: Simply extend the form rendering functions in `NodeFormPanel.tsx`

- **Adding new validation rules**: Extend `validateWorkflow` function in `lib/validation.ts`

## 🔍 How It Works

### Creating a Workflow

1. **Add Nodes**: Drag nodes from the right sidebar onto the canvas
2. **Connect Nodes**: Click and drag from a node's handle to another node's handle
3. **Configure Nodes**: Click on a node to open the configuration panel
4. **Validate**: Click "Validate" button to check for errors
5. **Test**: Click "Run" button to simulate workflow execution
6. **Save**: Click "Save" to export workflow as JSON

### Workflow Validation

The validation system checks for:
- Exactly one start node
- Exactly one end node
- Required fields on each node type
- Disconnected nodes
- Cycles in the workflow graph
- Missing connections from start/end nodes

### Simulation

The simulation engine:
- Validates workflow structure
- Executes each node in sequence
- Checks for missing required fields
- Returns step-by-step execution log with timestamps
- Provides error messages for failed steps

## 🧪 Testing

Currently, testing is done manually through the UI. The application includes:
- Workflow validation panel
- Simulation/test panel with execution logs
- Error handling and display

## 📝 Assumptions

1. **No Authentication**: As specified, no authentication or backend persistence is implemented
2. **Single Workflow**: The application manages one workflow at a time
3. **Browser Storage**: Workflows are not persisted (would require localStorage/backend)
4. **Mock Data**: All API calls use mock data with simulated delays
5. **Node Positioning**: Nodes are positioned manually by dragging (no auto-layout)

## 🚧 What Would Be Added With More Time

1. **Import Functionality**: File upload to import JSON workflows
2. **Undo/Redo**: Full implementation of history management
3. **Mini-map**: Integration of React Flow minimap for navigation
4. **Node Templates**: Pre-configured node templates for common workflows
5. **Auto-layout**: Automatic node positioning algorithms
6. **Node Version History**: Track changes to nodes over time
7. **Visual Error Indicators**: Show validation errors directly on nodes
8. **Keyboard Shortcuts**: More keyboard shortcuts for common actions
9. **Workflow Templates**: Pre-built workflow templates (onboarding, leave approval, etc.)
10. **Export Formats**: Export to different formats (PDF, PNG, etc.)

## 🛠️ Technology Stack

- **React 19** - UI framework
- **TypeScript** - Type safety
- **React Flow 11** - Workflow canvas
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Styling
- **Lucide React** - Icons

## 📄 License

This is a prototype/demo project.

## 👤 Author

Built as a technical assessment demonstrating React and React Flow proficiency.


