# CLAUDE.md - AI Assistant Guidelines

> Guidelines for AI assistants working with the Trajectory-Mixer-Acoustic-Data-Analysis repository.

## Project Overview

**Trajectory-Mixer-Acoustic-Data-Analysis** is a data analysis project focused on processing and analyzing acoustic data with trajectory mixing techniques. The project is in its initial development phase.

### Project Purpose
- Analyze acoustic data collected from trajectory-based experiments
- Implement signal processing algorithms for acoustic measurements
- Provide data visualization and analysis tools for trajectory mixing scenarios

### Current Status
- **Phase**: Initial setup and planning
- **Repository State**: Newly initialized with basic documentation

## Repository Structure

```
Trajectory-Mixer-Acoustic-Data-Analysis-/
├── CLAUDE.md              # AI assistant guidelines (this file)
├── README.md              # Project documentation and overview
├── src/                   # Source code (to be created)
│   ├── analysis/          # Data analysis modules
│   ├── processing/        # Signal processing utilities
│   └── visualization/     # Plotting and visualization tools
├── data/                  # Data files (to be created)
│   ├── raw/               # Raw acoustic data
│   └── processed/         # Processed/cleaned data
├── tests/                 # Test files (to be created)
├── notebooks/             # Jupyter notebooks for exploration (to be created)
├── docs/                  # Additional documentation (to be created)
└── config/                # Configuration files (to be created)
```

## Development Conventions

### Git Workflow

1. **Branch Naming**:
   - Feature branches: `feature/<description>`
   - Bug fixes: `fix/<description>`
   - Documentation: `docs/<description>`
   - Claude AI branches: `claude/<description>-<session-id>`

2. **Commit Messages**:
   - Use clear, descriptive messages
   - Start with a verb (Add, Fix, Update, Remove, Refactor)
   - Keep the subject line under 72 characters
   - Example: `Add acoustic signal processing module`

3. **Pull Requests**:
   - Provide clear description of changes
   - Reference any related issues
   - Ensure all tests pass before merging

### Code Style Guidelines

#### Python (Primary Language - Expected)
- Follow PEP 8 style guidelines
- Use type hints for function signatures
- Document functions with docstrings (Google style)
- Maximum line length: 100 characters

```python
def process_acoustic_data(data: np.ndarray, sample_rate: int) -> np.ndarray:
    """Process raw acoustic data with signal filtering.

    Args:
        data: Raw acoustic signal data as numpy array.
        sample_rate: Sampling rate in Hz.

    Returns:
        Processed acoustic data array.
    """
    pass
```

#### File Naming
- Use lowercase with underscores: `acoustic_processor.py`
- Test files: `test_<module_name>.py`
- Configuration files: `config_<purpose>.yaml`

### Dependencies Management

When the project adds dependencies:
- Use `requirements.txt` for pip dependencies
- Consider using `pyproject.toml` for modern Python packaging
- Pin dependency versions for reproducibility
- Separate dev dependencies from production dependencies

## Key Commands

### Environment Setup (Future)
```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
# or
.\venv\Scripts\activate   # Windows

# Install dependencies
pip install -r requirements.txt
```

### Running Tests (Future)
```bash
# Run all tests
pytest tests/

# Run with coverage
pytest --cov=src tests/
```

### Data Processing (Future)
```bash
# Example command structure for data processing scripts
python src/analysis/main.py --input data/raw/ --output data/processed/
```

## AI Assistant Instructions

### When Working on This Repository

1. **Before Making Changes**:
   - Read relevant files to understand existing code
   - Check current branch and git status
   - Understand the context of the requested changes

2. **Code Quality**:
   - Write clean, well-documented code
   - Follow the established code style guidelines
   - Include appropriate error handling
   - Add type hints for Python functions

3. **Testing**:
   - Write tests for new functionality
   - Ensure existing tests pass after changes
   - Use descriptive test names

4. **Documentation**:
   - Update README.md for significant changes
   - Add inline comments for complex logic
   - Document new functions and classes

5. **Security**:
   - Never commit sensitive data (API keys, credentials)
   - Be cautious with file paths and user input
   - Validate external data before processing

### Acoustic Data Analysis Context

When working with acoustic data in this project:

1. **Signal Processing Considerations**:
   - Be aware of sampling rates and Nyquist frequency
   - Consider windowing functions for spectral analysis
   - Handle edge cases in signal boundaries

2. **Data Formats**:
   - Support common audio formats (WAV, FLAC)
   - Handle multi-channel audio data
   - Consider memory efficiency for large datasets

3. **Trajectory Data**:
   - Understand coordinate systems being used
   - Handle time synchronization between acoustic and trajectory data
   - Consider interpolation for mismatched sampling rates

### Common Tasks

#### Adding a New Analysis Module
1. Create module in `src/analysis/`
2. Add corresponding tests in `tests/`
3. Update imports in `src/analysis/__init__.py`
4. Document the module's purpose and usage

#### Processing New Data
1. Place raw data in `data/raw/`
2. Create or update processing scripts
3. Save outputs to `data/processed/`
4. Document data transformations applied

#### Creating Visualizations
1. Use matplotlib or plotly for plots
2. Save figures in appropriate format (PNG, SVG)
3. Include axis labels and legends
4. Consider colorblind-friendly palettes

## Architecture Notes

### Expected Tech Stack
- **Language**: Python 3.8+
- **Scientific Computing**: NumPy, SciPy
- **Data Handling**: Pandas
- **Visualization**: Matplotlib, Plotly
- **Audio Processing**: librosa, soundfile
- **Testing**: pytest

### Design Principles
1. **Modularity**: Keep analysis components separate and reusable
2. **Reproducibility**: Document all processing steps and parameters
3. **Scalability**: Design for handling large acoustic datasets
4. **Clarity**: Prioritize readable code over clever optimizations

## Troubleshooting

### Common Issues (To Be Documented)
- Audio file format compatibility
- Memory issues with large datasets
- Dependency conflicts

### Getting Help
- Check existing documentation
- Review test files for usage examples
- Open an issue for bugs or feature requests

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 0.1.0   | 2026-02-03 | Initial repository setup |

---

*This document should be updated as the project evolves. Last updated: 2026-02-03*
