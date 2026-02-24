# 🚀 Vue FormCraft

[Vue.js](https://vuejs.org/)
[Element UI](https://element.eleme.io/)

> A powerful, dynamic form builder built with Vue.js - Create intelligent forms with real-time validation, custom field types, and seamless data integration.

## ✨ Features

- 🎯 **Dynamic Form Generation** - Automatically generates forms based on data schemas and configurations
- 🌐 **RTL Support** - Full Persian/Arabic language support with right-to-left layout
- 🔧 **Rich Field Types** - Support for 15+ field types including custom lookups, master-detail, file uploads
- ✅ **Advanced Validation** - Real-time client-side validation with Persian error messages
- 📱 **Responsive Design** - Mobile-first approach with Element UI components
- 🔄 **Real-time Updates** - Live form updates and data synchronization
- 📊 **Master-Detail Forms** - Complex relational data handling
- 📁 **File Management** - Integrated file upload and management system
- 🕒 **History Tracking** - Complete audit trail for form submissions
- 🎨 **Template System** - Customizable form layouts and templates

## 🏗️ Architecture

### Core Structure

```
src/
├── api/                    # Data API integration layer
│   ├── index.js           # Main API functions (CRUD operations)
│   ├── type.js            # Type definitions and constants
│   └── utils.js           # HTTP utilities and request helpers
├── components/            # Vue.js form components
│   ├── App.js             # Root application component
│   ├── Field.js           # Dynamic field renderer (15+ field types)
│   ├── PageContent.js     # Main form container with validation
│   ├── MasterDetail/      # Complex master-detail relationship components
│   └── [FieldTypes]/      # Individual field type implementations
├── store/                 # Vuex state management
│   ├── index.js           # Store configuration
│   └── actions.js         # Async actions for data operations
├── templates/             # Form layout templates
├── widgets/               # Reusable stateless UI widgets
├── services/              # Business logic services
└── constants/             # Application constants
```

### Component Architecture

#### 1. **Field System** (`src/components/Field.js`)

Dynamic field renderer that maps data field types to Vue components:

```javascript
// Supported Field Types:
- Text, TextArea, Number, Boolean
- DateTime, Time, Choice, MultiChoice
- Lookup, LookupMulti, CustomSelect, CustomMultiSelect
- MasterDetail, File Upload, ComputedText, CustomComputedField
```

#### 2. **API Layer** (`src/api/`)

RESTful data integration with functional programming approach:

- **CRUD Operations**: Data management and item operations
- **Field Discovery**: Dynamic field schema retrieval
- **File Operations**: Upload, download, delete functionality
- **Query Builder**: Dynamic data query construction

#### 3. **State Management** (`src/store/`)

Centralized Vuex store managing:

- Form field definitions and values
- Validation states and error handling
- Loading states and server responses
- Template and layout configurations

#### 4. **Template System** (`src/templates/`)

Flexible layout system supporting:

- Single/Two-column layouts
- Custom responsive grids
- Conditional field visibility
- Dynamic section grouping

### Data Flow

```mermaid
graph TD
    A[Data Source] --> B[API Layer]
    B --> C[Vuex Store]
    C --> D[Field Component]
    D --> E[User Input]
    E --> F[Validation]
    F --> G[State Update]
    G --> H[Auto Save/Manual Save]
    H --> I[Data Update]
```



## 🚀 Quick Start

### Prerequisites

- Node.js >= 4.0.0
- npm >= 3.0.0
- Modern web browser with ES6 support

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd vue-formcraft

# Install dependencies
npm install

# Configure data connections
# Edit src/constants/index.js with your API settings
```

### Development

```bash
# Start development server with hot reload
npm run dev
# Opens at http://localhost:8080

# Run with production build
npm run build
```

### Testing

```bash
# Run unit tests
npm run unit

# Run end-to-end tests
npm run e2e

# Run all tests
npm test

# Lint code
npm run lint
```

## 🔧 Configuration

### Data Integration

1. **Data Source Configuration**: Configure target data sources in `src/constants/index.js`
2. **Field Mapping**: Customize field type mappings in `src/components/Field.js`
3. **API Endpoints**: Set API endpoints in `src/api/index.js`
4. **Authentication**: Configure authentication method in API utils

### Customization

#### Adding Custom Field Types

```javascript
// 1. Create new component in src/components/
export default {
  name: 'CustomField',
  props: ['fieldId'],
  // Field implementation
}

// 2. Register in Field.js
case 'CustomType':
  return <CustomField fieldId={this.fieldId} onChange={this.change} />
```

#### Custom Templates

```javascript
// Create new template in src/templates/
export default {
  name: 'CustomTemplate',
  // Template layout logic
}
```

## 🌐 Internationalization

Built-in support for:

- **Persian (fa)**: Complete RTL interface with Persian calendar
- **Arabic**: RTL layout support
- **English**: Standard LTR layout

Validation messages are fully localized with context-aware Persian translations.

## 🔒 Security Features

- **Input Sanitization**: XSS protection on all user inputs
- **CSRF Protection**: Request token integration
- **File Upload Security**: Type validation and size restrictions
- **Access Control**: Permission-based field visibility

## 📦 Dependencies

### Core Framework

- **Vue.js 2.3.2**: Progressive JavaScript framework
- **Vuex 2.3.1**: State management
- **Vue Router 2.3.1**: Client-side routing

### UI Components

- **Element UI 1.3.1**: Vue.js desktop UI toolkit
- **Animate.css**: CSS animations

### Validation & Utilities

- **VeeValidate 2.0**: Form validation
- **Moment Persian**: Persian calendar support
- **Ramda**: Functional programming utilities

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'Add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

For support and questions:

- Create an [issue](https://github.com/your-repo/issues)
- Check the [documentation](https://github.com/your-repo/wiki)
- Contact: [your-email@domain.com](mailto:your-email@domain.com)

---

**Built with ❤️ for Vue.js developers**