# 🏠 AirBnB Clone - Command Line Interface

A Python-based command interpreter that serves as the foundation for a comprehensive AirBnB clone application. This project implements a robust backend management system with object-oriented design principles and persistent data storage.

## 📋 Project Overview

This repository contains the first phase of building a full-stack AirBnB clone. The command-line interpreter provides a powerful interface for managing application data models, laying the groundwork for future development stages including web templating, database integration, RESTful APIs, and frontend interfaces.

## 🎯 Key Features

- **Interactive Command Console**: A custom shell for managing AirBnB objects through an intuitive command-line interface
- **Object-Oriented Architecture**: Well-structured class hierarchy with a BaseModel parent class
- **Data Persistence**: JSON-based file storage engine for reliable data serialization
- **Comprehensive Testing**: Full unittest coverage ensuring code reliability and maintainability
- **CRUD Operations**: Complete Create, Read, Update, and Delete functionality for all models

## 🏗️ Architecture

### Core Components

1. **BaseModel**: Foundation class handling:
   - Unique instance identification via UUID
   - Timestamp tracking (creation and modification)
   - Serialization/deserialization methods
   - String representation

2. **Data Models**: Domain-specific classes inheriting from BaseModel:
   - `User` - User account management
   - `State` - Geographic state information
   - `City` - City data with state relationships
   - `Amenity` - Property amenities
   - `Place` - Accommodation listings
   - `Review` - User reviews and ratings

3. **Storage Engine**: File-based persistence layer (`FileStorage`):
   - JSON serialization pipeline
   - Object lifecycle management
   - Data integrity maintenance

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- Operating System: Linux, macOS, or Windows

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/alu-AirBnB_clone.git
cd alu-AirBnB_clone
```

2. Ensure Python is properly installed:
```bash
python3 --version
```

### Launching the Console

**Interactive Mode:**
```bash
./console.py
```

**Non-Interactive Mode:**
```bash
echo "help" | ./console.py
```

## 💻 Usage

### Available Commands

| Command | Description | Syntax |
|---------|-------------|--------|
| `create` | Create a new instance | `create <ClassName>` |
| `show` | Display instance details | `show <ClassName> <id>` |
| `destroy` | Delete an instance | `destroy <ClassName> <id>` |
| `all` | List all instances | `all` or `all <ClassName>` |
| `update` | Modify instance attributes | `update <ClassName> <id> <attribute> <value>` |
| `quit` | Exit the console | `quit` or `EOF` |
| `help` | Display command help | `help` or `help <command>` |

### Usage Examples

```bash
(hbnb) create User
3c9b1e63-5f4a-4d8e-9b2c-7a8f1e4d6c9a

(hbnb) show User 3c9b1e63-5f4a-4d8e-9b2c-7a8f1e4d6c9a
[User] (3c9b1e63-5f4a-4d8e-9b2c-7a8f1e4d6c9a) {'id': '3c9b1e63-5f4a-4d8e-9b2c-7a8f1e4d6c9a', 'created_at': '2026-01-17T10:30:45.123456', 'updated_at': '2026-01-17T10:30:45.123456'}

(hbnb) update User 3c9b1e63-5f4a-4d8e-9b2c-7a8f1e4d6c9a email "user@example.com"

(hbnb) all User
["[User] (3c9b1e63-5f4a-4d8e-9b2c-7a8f1e4d6c9a) {'id': '3c9b1e63-5f4a-4d8e-9b2c-7a8f1e4d6c9a', ...}"]

(hbnb) destroy User 3c9b1e63-5f4a-4d8e-9b2c-7a8f1e4d6c9a
```

## 🧪 Testing

The project includes comprehensive unit tests for all modules.

### Running Tests

**All tests:**
```bash
python3 -m unittest discover tests
```

**Specific test module:**
```bash
python3 -m unittest tests.test_models.test_base_model
```

**Verbose output:**
```bash
python3 -m unittest discover tests -v
```

## 📁 Project Structure

```
alu-AirBnB_clone/
├── console.py              # Command interpreter entry point
├── models/                 # Data models directory
│   ├── base_model.py      # BaseModel class
│   ├── user.py            # User model
│   ├── state.py           # State model
│   ├── city.py            # City model
│   ├── amenity.py         # Amenity model
│   ├── place.py           # Place model
│   ├── review.py          # Review model
│   └── engine/
│       └── file_storage.py # JSON storage engine
├── tests/                  # Unit tests
│   └── test_models/
│       ├── test_base_model.py
│       ├── test_user.py
│       └── test_engine/
│           └── test_file_storage.py
└── web_static/            # Static HTML/CSS files
```

## 🔄 Data Flow

```
Instance ↔ Dictionary ↔ JSON String ↔ File Storage
```

1. Objects are instantiated from classes
2. Converted to dictionary representation
3. Serialized to JSON strings
4. Persisted to file storage
5. Reverse process for data retrieval

## 🛠️ Technical Implementation

### Object Serialization Pipeline

The project implements a sophisticated serialization mechanism:

- **Instance to Dictionary**: Objects convert their attributes to dictionary format
- **Dictionary to JSON**: Python dictionaries are serialized to JSON strings
- **JSON to File**: JSON strings are written to persistent storage
- **Bidirectional Flow**: Complete support for deserialization in reverse order

### Storage System

The FileStorage engine provides:
- Singleton pattern implementation
- Automatic file handling
- Safe read/write operations
- Data integrity checks

## 🤝 Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

### Development Guidelines

1. Follow PEP 8 style guidelines
2. Write comprehensive unit tests
3. Document all functions and classes
4. Use meaningful variable names
5. Keep functions focused and modular

## 📝 Authors

See the [AUTHORS](AUTHORS) file for the list of contributors to this project.

## 📄 License

This project is part of the ALU Software Engineering curriculum.

## 🔮 Future Enhancements

- MySQL database integration
- RESTful API with Flask
- Dynamic web interface with JavaScript
- User authentication and authorization
- Advanced search and filtering
- Image upload and management
- Booking system implementation
- Payment gateway integration
- Real-time notifications
- Multi-language support

## 📚 Learning Objectives

Through this project, you will master:

- Python package creation and management
- Command-line interface development
- Object-oriented programming principles
- Unit testing with unittest framework
- JSON serialization/deserialization
- File I/O operations
- UUID generation and handling
- DateTime manipulation
- Argument parsing
- Code documentation

## 🎓 Acknowledgments

This project is developed as part of the African Leadership University (ALU) Software Engineering program. Special thanks to all contributors and mentors who supported this learning journey.

---

*Built with ❤️ as part of the ALU Software Engineering Program*
