# MinerU Repository Analysis

## 1. Repository Metadata

**Repository URL**: https://github.com/opendatalab/MinerU

**Description**: Transforms complex documents like PDFs into LLM-ready markdown/JSON for your Agentic workflows.

**Metadata**:
- **GitHub Stars**: 54,382
- **Last Commit**: February 9, 2026
- **License**: AGPL-3.0
- **Current Version**: 2.7.6 (as of Feb 2026)
- **Python Support**: 3.10 - 3.13
- **Platforms**: Windows, Linux, macOS

---

## 2. Project Summary

**Main Function**: MinerU is a state-of-the-art PDF document parsing tool that transforms complex PDF documents into machine-readable formats (Markdown, JSON) optimized for Large Language Model (LLM) processing and AI agent workflows.

**Origin**: MinerU was born during the pre-training process of InternLM, focusing on solving symbol conversion issues in scientific literature and contributing to technological development in the era of large models.

**Key Technologies**:
- **Vision Language Models (VLM)**: For high-accuracy document understanding
- **Deep Learning**: YOLO-based layout detection (DocLayout-YOLO)
- **OCR**: Multi-language OCR with PaddleOCR and PyTorch implementations
- **Formula Recognition**: UniMERNet for LaTeX formula extraction
- **Table Recognition**: RapidTable and TableStructureRec integration
- **Python Stack**: PyTorch, Transformers, OpenCV, Pillow, FastAPI, Gradio
- **Inference Frameworks**: vLLM, LMDeploy, MLX (for acceleration)

---

## 3. Core System Architecture

### A. Processing Backends (Three Options)

#### 1. **Pipeline Backend** - Traditional, CPU-friendly
- Uses local deep learning models
- Components: Layout detection, OCR, formula recognition, table extraction
- Best for general use cases with moderate accuracy
- Pure CPU support available
- Models: YOLO-based layout detector, PaddleOCR

#### 2. **VLM Backend** - Vision Language Model, High Accuracy
- Uses powerful multimodal language models
- Supports local inference or remote HTTP servers
- Models: MinerU VLM (custom trained), supports OpenAI-compatible servers
- Supports various inference engines: Transformers, vLLM, LMDeploy, MLX
- Higher accuracy but requires more computational resources

#### 3. **Hybrid Backend** (Latest, Default) - Best of Both Worlds
- Combines pipeline and VLM advantages
- Direct text extraction from text PDFs (no hallucination)
- VLM for complex document understanding
- Optional inline formula recognition
- Adaptive engine selection based on environment

### B. Core Data Flow

```
PDF Input
    ↓
PDF Classification (Text vs OCR)
    ↓
Image Extraction & Preprocessing
    ↓
Document Parsing Backend Selection
    ├→ Pipeline: Layout Detection → Reading Order → Block Extraction
    ├→ VLM: Direct vision-language understanding
    └→ Hybrid: Conditional pipeline + VLM
    ↓
OCR Processing (if needed)
    ↓
Formula Recognition & LaTeX Conversion
    ↓
Table Recognition & HTML Generation
    ↓
Content Ordering (Reading Order Model)
    ↓
Middle JSON Generation
    ↓
Output Formatting (Markdown, JSON, HTML)
    ↓
Output Files (MD, Images, JSON, Visualizations)
```

### C. Main Processing Components

**Layout Analysis** (`mineru/model/layout/`)
- DocLayout-YOLO: Detects and classifies document elements
- Bounding box generation for all content blocks

**Reading Order** (`mineru/model/reading_order/`)
- Determines correct reading sequence for complex layouts
- XY-cut algorithm for column detection
- Layout reader for spatial content ordering

**OCR Processing** (`mineru/model/ocr/`)
- PaddleOCR-based text recognition
- Support for 109 languages
- EXIF orientation auto-correction
- Confidence scoring

**Formula Recognition** (`mineru/model/mfr/`)
- UniMERNet: Mathematical formula detection and LaTeX conversion
- Inline and display formula handling
- Configurable enable/disable

**Table Recognition** (`mineru/model/table/`)
- RapidTable integration
- Cell detection and structure recognition
- HTML output generation
- Cross-page table merging

**Image Orientation** (`mineru/model/ori_cls/`)
- PaddlePaddle-based orientation classification
- Automatic rotation correction

**Data Reading/Writing** (`mineru/data/`)
- Support for local filesystem, HTTP, S3 storage
- Flexible I/O abstraction

---

## 4. README Quick Start Section

### Installation

**Using pip/uv**:
```bash
pip install --upgrade pip
pip install uv
uv pip install -U "mineru[all]"
```

**From source**:
```bash
git clone https://github.com/opendatalab/MinerU.git
cd MinerU
uv pip install -e .[all]
```

**Docker deployment** available for simplified environment setup.

### Basic Usage

**For GPU acceleration (recommended)**:
```bash
mineru -p <input_path> -o <output_path>
```

**For CPU-only environment**:
```bash
mineru -p <input_path> -o <output_path> -b pipeline
```

### Online Experience Options
1. **MinerU.net** - Official web application with full features (login required)
2. **Gradio Demo** - Simple WebUI on ModelScope or HuggingFace (no login)
3. **Google Colab** - Free cloud-based testing

---

## 5. Examples Folder Contents

**Location**: `/demo/`

### Demo Files
- **demo.py**: Complete working example demonstrating all parsing backends
- **pdfs/**: Sample PDF files for testing
  - demo1.pdf
  - demo2.pdf
  - demo3.pdf
  - small_ocr.pdf

### What demo.py Demonstrates

**Key Functions**:
1. `do_parse()` - Core parsing function
   - Accepts PDF bytes, languages, backend selection
   - Handles multiple output formats
   - Page range selection support
   - Layout and span visualization options

2. `_process_output()` - Output handling
   - Generates markdown files
   - Creates visualization PDFs (layout/span bounding boxes)
   - Exports intermediate JSON formats
   - Saves model outputs for debugging
   - Supports multiple markdown variants

3. `parse_doc()` - High-level API
   - Batch PDF processing
   - Language auto-detection
   - Backend switching
   - Remote server support for HTTP-based backends

### Example Usage Pattern
```python
from demo.demo import parse_doc
from pathlib import Path

pdf_files = [Path("document.pdf")]
parse_doc(
    pdf_files,
    output_dir="./output",
    backend="hybrid-auto-engine",  # or "pipeline", "vlm-auto-engine"
    method="auto",  # auto, txt, or ocr
    lang="ch"  # Chinese, English, etc.
)
```

### Backend Examples in Demo
- `hybrid-auto-engine` - Next-generation default (recommended)
- `pipeline` - General-purpose CPU-friendly
- `vlm-auto-engine` - High accuracy via local computing
- `vlm-http-client` - High accuracy via remote server
- `hybrid-http-client` - Hybrid with remote processing

---

## 6. Project Structure & Organization

### Root-Level Files
```
MinerU/
├── README.md                 # Main documentation
├── LICENSE.md                # AGPL-3.0 license
├── pyproject.toml            # Package configuration
├── mineru.template.json      # Configuration template
├── MinerU_CLA.md            # Contributor License Agreement
├── SECURITY.md              # Security policy
```

### Main Package (`mineru/`)
```
mineru/
├── __init__.py              # Package initialization
├── version.py               # Version info
├── cli/                     # Command-line interfaces
│   ├── client.py           # Main CLI entry (mineru command)
│   ├── common.py           # Shared CLI utilities
│   ├── fast_api.py         # REST API server
│   ├── gradio_app.py       # Web UI application
│   ├── vlm_server.py       # VLM inference servers
│   └── models_download.py  # Model management CLI
│
├── backend/                 # Parsing backends
│   ├── pipeline/           # Traditional ML pipeline
│   │   ├── pipeline_analyze.py           # Main analyzer
│   │   ├── model_init.py                # Model initialization
│   │   ├── model_json_to_middle_json.py # Data conversion
│   │   ├── pipeline_magic_model.py      # Model wrapper
│   │   ├── pipeline_middle_json_mkcontent.py # Output generation
│   │   └── batch_analyze.py             # Batch processing
│   │
│   ├── vlm/                # Vision Language Model backend
│   │   ├── vlm_analyze.py              # VLM analyzer
│   │   ├── model_output_to_middle_json.py # Conversion
│   │   └── vlm_middle_json_mkcontent.py   # Output generation
│   │
│   └── hybrid/             # Hybrid backend (Latest)
│       ├── hybrid_analyze.py           # Hybrid analyzer
│       └── hybrid_model_output_to_middle_json.py # Conversion
│
├── model/                  # Machine learning models
│   ├── layout/             # Document layout detection (YOLO)
│   ├── ocr/                # Optical Character Recognition
│   ├── mfr/                # Math Formula Recognition (UniMERNet)
│   ├── mfd/                # Formula Detection
│   ├── table/              # Table Recognition
│   ├── ori_cls/            # Image Orientation Classification
│   ├── reading_order/      # Reading Order Determination
│   ├── vlm/                # Vision-Language Model interface
│   └── utils/              # Model utilities
│
├── data/                   # Data I/O
│   ├── data_reader_writer.py  # File I/O abstraction
│   ├── io/                    # I/O backends
│   │   ├── base.py           # Base I/O classes
│   │   ├── http.py           # HTTP I/O
│   │   ├── s3.py             # S3 storage
│   └── utils/                # Data utilities
│
├── utils/                  # Utility functions
│   ├── cli_parser.py          # CLI argument parsing
│   ├── config_reader.py       # Configuration management
│   ├── format_utils.py        # Format conversions
│   ├── model_utils.py         # Model utilities
│   ├── engine_utils.py        # Inference engine selection
│   ├── pdf_reader.py          # PDF reading
│   ├── pdf_classify.py        # PDF type classification
│   ├── pdf_image_tools.py     # PDF image extraction
│   ├── ocr_utils.py           # OCR utilities
│   ├── draw_bbox.py           # Visualization utilities
│   ├── block_sort.py          # Block sorting algorithms
│   ├── enum_class.py          # Enumeration definitions
│   └── ... (30+ utility modules)
│
└── resources/              # Pre-trained models and assets
```

### Supporting Directories
```
demo/                       # Working examples
├── demo.py                # Complete example script
├── pdfs/                  # Sample PDF files
└── output/               # Example output directory

docs/                      # Documentation
├── en/                   # English docs
├── zh/                   # Chinese docs
└── images/               # Documentation images

projects/                  # Related projects
└── ... (additional tools)

docker/                    # Docker deployment
└── compose.yaml

tests/                     # Test suite
├── unittest/
└── ...

.github/                   # GitHub configuration
├── workflows/            # CI/CD
└── ...
```

---

## 7. Configuration System

**Configuration File**: `~/.mineru/mineru.json` (or custom location)

**Template** (`mineru.template.json`):
```json
{
    "bucket_info": {...},           // Cloud storage credentials
    "latex-delimiter-config": {...},// LaTeX output formatting
    "llm-aided-config": {...},      // LLM enhancement settings
    "models-dir": {                 // Model storage locations
        "pipeline": "",
        "vlm": ""
    },
    "config_version": "1.3.1"
}
```

**Key Configuration Options**:
- Model directories (pipeline and VLM)
- Cloud storage (S3) credentials
- LaTeX delimiters for output formatting
- LLM-aided title generation (Qwen)

---

## 8. Key Features

**Content Extraction**:
- Removes headers, footers, footnotes, page numbers
- Preserves document structure (headings, paragraphs, lists)
- Maintains semantic coherence

**Format Support**:
- Input: PDF, PNG, JPG, JPEG, JP2, WEBP, GIF, BMP
- Output: Markdown (multiple variants), JSON, HTML (tables)
- Middle JSON format for debugging/integration

**Advanced Capabilities**:
- Formula recognition and LaTeX conversion
- Table extraction as HTML
- Image extraction with descriptions
- 109-language OCR support
- Automatic scanned PDF detection
- Reading order detection for complex layouts
- Cross-page table merging

**Hardware Support**:
- Pure CPU processing
- GPU acceleration (CUDA)
- NPU acceleration (CANN)
- Apple Silicon (MPS)
- Domestic computing platforms (Ascend, Kunlunxin, etc.)

---

## 9. Installation Dependencies

**Core Dependencies**:
- PyTorch 2.6+
- Transformers 4.49+
- OpenCV 4.11+
- Pillow 11.0+
- FastAPI, Gradio, Uvicorn (for web interfaces)
- Loguru (logging)

**Optional Dependencies**:
- vLLM 0.10+ (for vLLM inference)
- LMDeploy 0.10+ (for LMDeploy inference)
- MLX-VLM 0.3+ (for Apple Silicon)

**Model Dependencies**:
- YOLO (DocLayout-YOLO)
- PaddleOCR
- UniMERNet
- RapidTable
- MinerU custom VLM models

---

## 10. Output Formats

### Markdown Output
- **MM_MD**: Multimodal Markdown with embedded images
- **Pure_MD**: Plain markdown text only
- **Jsonl_Markdown**: Line-by-line JSON format

### JSON Output
- **Content List**: Hierarchical document structure
- **Middle JSON**: Intermediate format with layout details
- **Model Output**: Raw model predictions for debugging

### Visualization Output
- **Layout PDF**: Bounding boxes for detected elements
- **Span PDF**: Character-level segmentation visualization

---

## 11. Technical Highlights

### Innovation Points
1. **Decoupled Architecture**: Separable text extraction and understanding
2. **Multi-Backend Support**: Choose between speed, accuracy, and resources
3. **Adaptive Processing**: Auto-detects PDF type and selects appropriate method
4. **VLM Integration**: State-of-the-art vision-language model support
5. **International Support**: 109-language OCR, multi-language models
6. **Extensibility**: Pluggable backends, I/O adapters, and inference engines

### Performance Metrics
- End-to-End accuracy based on OmniDocBench v1.5
- Hybrid backend offers best accuracy/speed tradeoff
- Batch processing support for efficiency

---

## 12. Development Information

**Maintenance Status**: Active (Last commit Feb 9, 2026)

**Commit History**: 4,822 commits

**Community**: Discord and WeChat communities available

**Contributing**: Contributor License Agreement required (MinerU_CLA.md)

**Testing**: pytest-based test suite with coverage tracking

