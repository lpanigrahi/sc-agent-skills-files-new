# MinerU Repository - Complete Analysis

## Executive Summary

**MinerU** is a state-of-the-art, production-ready PDF document parsing tool developed by OpenDataLab that transforms complex PDFs into LLM-ready Markdown and JSON formats. With 54,382 GitHub stars and active maintenance (last commit Feb 9, 2026), it represents the cutting edge of document digitization technology.

---

## 1. REPOSITORY METADATA

**Official Repository**: https://github.com/opendatalab/MinerU

**Key Statistics**:
| Metric | Value |
|--------|-------|
| GitHub Stars | 54,382 |
| Last Commit | February 9, 2026 |
| Total Commits | 4,822 |
| License | AGPL-3.0 |
| Current Version | 2.7.6 |
| Python Support | 3.10 - 3.13 |
| Supported Platforms | Windows, Linux, macOS |

---

## 2. PROJECT DESCRIPTION & MAIN FUNCTION

**What is MinerU?**

MinerU is a comprehensive document parsing solution that converts complex PDF documents into machine-readable formats optimized for AI workflows. It was originally developed during the pre-training process of the InternLM language model, addressing the critical need for accurate symbol and formula conversion in scientific literature.

**Core Purpose**: Transform PDFs into LLM-ready content for:
- Agentic workflows and AI systems
- RAG (Retrieval-Augmented Generation) applications
- Document understanding and analysis
- Training data generation
- Content digitization

---

## 3. TECHNOLOGIES USED

### Primary Technologies
- **Vision Language Models (VLM)**: MinerU custom VLM for document understanding
- **Deep Learning**: YOLO-based layout detection (DocLayout-YOLO)
- **Computer Vision**: OpenCV, Pillow, scikit-image
- **OCR**: PaddleOCR with PyTorch backend (109 languages)
- **Formula Recognition**: UniMERNet for LaTeX conversion
- **Table Recognition**: RapidTable and TableStructureRec
- **Inference Frameworks**: vLLM, LMDeploy, MLX, Transformers
- **Web Frameworks**: FastAPI, Gradio
- **Deep Learning**: PyTorch 2.6+, Transformers 4.49+

### Supporting Libraries
- pdfminer.six, pypdfium2, pypdf (PDF processing)
- beautifulsoup4 (HTML parsing)
- loguru (structured logging)
- boto3 (S3 integration)
- click (CLI framework)

---

## 4. CORE SYSTEM ARCHITECTURE

### Processing Pipeline Architecture

```
PDF Document Input
        ↓
    [Classification Layer]
    └─→ Classify as: Text PDF vs Scanned PDF
        ↓
    [Image Extraction Layer]
    └─→ Extract pages as images with metadata
        ↓
    [Backend Selection Layer]
    ├─→ Pipeline: Traditional ML approach
    ├─→ VLM: Vision-Language Model approach
    └─→ Hybrid: Adaptive combined approach (DEFAULT)
        ↓
    [Core Processing]
    ├─→ Layout Detection & Classification (YOLO)
    ├─→ OCR for text content (PaddleOCR)
    ├─→ Formula Detection & LaTeX Conversion
    ├─→ Table Recognition & HTML Generation
    ├─→ Image Description Extraction
    └─→ Reading Order Determination
        ↓
    [Content Normalization]
    ├─→ Remove headers/footers/page numbers
    ├─→ Determine reading order
    ├─→ Merge cross-page elements
    └─→ Structure preservation
        ↓
    [Output Generation]
    ├─→ Middle JSON (internal format)
    ├─→ Markdown (MM_MD, Pure_MD, JSONL)
    ├─→ JSON (Content list structure)
    ├─→ Visualizations (Layout/Span PDFs)
    └─→ Image Assets
        ↓
    Output Directory Structure
```

### Three Processing Backends

#### 1. Pipeline Backend
**File**: `/Users/lalatendu/git_repo/sc-agent-skills-files/cloned_repos/MinerU/mineru/backend/pipeline/pipeline_analyze.py`

- Traditional machine learning approach
- Components: YOLO layout detector, PaddleOCR, UniMERNet formula recognition
- Best for: General-purpose use with balanced accuracy/speed
- Hardware: CPU-friendly, GPU optional
- Advantages: Transparent, model-based, stable

#### 2. VLM Backend
**File**: `/Users/lalatendu/git_repo/sc-agent-skills-files/cloned_repos/MinerU/mineru/backend/vlm/vlm_analyze.py`

- Vision-Language Model approach
- Supports local inference or remote HTTP servers
- Inference engines: Transformers, vLLM, LMDeploy, MLX
- Best for: High accuracy on complex documents
- Hardware: GPU/NPU intensive
- Advantages: State-of-the-art accuracy, handles complex layouts

#### 3. Hybrid Backend (Latest, DEFAULT)
**File**: `/Users/lalatendu/git_repo/sc-agent-skills-files/cloned_repos/MinerU/mineru/backend/hybrid/hybrid_analyze.py`

- Combines pipeline and VLM advantages
- Direct text extraction from text PDFs (avoids hallucination)
- VLM for complex document understanding
- Adaptive engine selection
- Best for: Optimal balance of accuracy and resources
- Advantages: Next-generation approach, production-ready

### Core Processing Components

**Layout Analysis** (`/mineru/model/layout/`)
- DocLayout-YOLO: Detects text, figures, tables, headers, footers
- Outputs: Element bounding boxes and classifications
- File: `doclayoutyolo.py`

**Reading Order** (`/mineru/model/reading_order/`)
- Determines correct content sequence for complex layouts
- XY-cut algorithm for column detection
- Layout reader for spatial ordering
- Files: `layout_reader.py`, `xycut.py`

**OCR Processing** (`/mineru/model/ocr/`)
- PaddleOCR integration with PyTorch backend
- Support for 109 languages
- EXIF orientation auto-correction
- Confidence scoring
- File: `pytorch_paddle.py`

**Formula Recognition** (`/mineru/model/mfr/`)
- UniMERNet: Mathematical formula detection
- Outputs: LaTeX format
- Handles inline and display formulas
- Files: `unimernet/` directory with tokenizers and models

**Table Recognition** (`/mineru/model/table/`)
- RapidTable integration
- Cell detection and structure recognition
- HTML output generation
- Cross-page table merging
- Configurable enable/disable

**Image Orientation** (`/mineru/model/ori_cls/`)
- PaddlePaddle-based orientation classification
- Automatic rotation correction
- File: `paddle_ori_cls.py`

**Data I/O** (`/mineru/data/`)
- Local filesystem support
- HTTP/S3 cloud storage
- Flexible I/O abstraction
- Files: `base.py`, `http.py`, `s3.py`

---

## 5. README QUICK START

### Installation Methods

**Method 1: Using pip/uv (Recommended)**
```bash
pip install --upgrade pip
pip install uv
uv pip install -U "mineru[all]"
```

**Method 2: From Source**
```bash
git clone https://github.com/opendatalab/MinerU.git
cd MinerU
uv pip install -e .[all]
```

**Method 3: Docker Deployment**
```bash
# See docker/compose.yaml for full setup
docker-compose up
```

### Basic Usage

**GPU/Accelerated (Default)**:
```bash
mineru -p <input_pdf_or_directory> -o <output_directory>
```

**CPU-Only Mode**:
```bash
mineru -p <input_pdf_or_directory> -o <output_directory> -b pipeline
```

**With Options**:
```bash
mineru -p input.pdf -o output/ -b hybrid-auto-engine -m auto -l ch
```

### CLI Arguments
- `-p, --path`: Input PDF/directory (required)
- `-o, --output`: Output directory (required)
- `-b, --backend`: Choose backend (pipeline, vlm-auto-engine, hybrid-auto-engine, etc.)
- `-m, --method`: Parse method (auto, txt, ocr)
- `-l, --lang`: Language code (ch, en, korean, etc.)

### Online Experience
1. **MinerU.net** (Web App): https://mineru.net/
2. **HuggingFace Demo**: https://huggingface.co/spaces/opendatalab/MinerU
3. **ModelScope Demo**: https://www.modelscope.cn/studios/OpenDataLab/MinerU
4. **Google Colab**: Free cloud testing available

---

## 6. EXAMPLES & DEMO

**Location**: `/Users/lalatendu/git_repo/sc-agent-skills-files/cloned_repos/MinerU/demo/`

### Demo Files

**Main Script**: `demo.py`
- Comprehensive example showing all backends
- 406 lines of well-documented code
- File: `/mineru/backend/pipeline/pipeline_analyze.py` (line 1-50 shows pattern)

**Sample PDFs**:
- `demo1.pdf` - Standard document
- `demo2.pdf` - Complex layout
- `demo3.pdf` - Multi-column document
- `small_ocr.pdf` - Scanned document (OCR)

### Key Functions in demo.py

**1. `do_parse()` Function**
```python
def do_parse(
    output_dir,                    # Output directory
    pdf_file_names: list[str],     # PDF file names
    pdf_bytes_list: list[bytes],   # PDF byte content
    p_lang_list: list[str],        # Languages per PDF
    backend="hybrid-auto-engine",  # Parsing backend
    parse_method="auto",           # Parse method (auto/txt/ocr)
    formula_enable=True,           # Formula recognition
    table_enable=True,             # Table recognition
    server_url=None,               # Remote server URL
    f_draw_layout_bbox=True,       # Layout visualization
    f_draw_span_bbox=True,         # Span visualization
    f_dump_md=True,                # Markdown output
    f_dump_middle_json=True,       # Middle JSON output
    f_dump_model_output=True,      # Model output debug
    f_dump_orig_pdf=True,          # Original PDF copy
    f_dump_content_list=True,      # Content list JSON
    f_make_md_mode=MakeMode.MM_MD, # Markdown variant
    start_page_id=0,               # Start page
    end_page_id=None               # End page
):
```

**2. `_process_output()` Function**
Handles post-processing:
- Layout visualization PDFs
- Span bounding box PDFs
- Markdown generation (multiple formats)
- Content list JSON export
- Middle JSON (internal format)
- Model output for debugging

**3. `parse_doc()` Function**
High-level batch API:
- Accepts list of PDF paths
- Supports batch processing
- Language detection
- Backend switching
- Remote server support

### Example Usage Pattern

```python
from demo.demo import parse_doc
from pathlib import Path

# Simple usage
pdf_files = [Path("document.pdf")]
parse_doc(
    pdf_files,
    output_dir="./output",
    backend="hybrid-auto-engine",
    method="auto",
    lang="ch"
)

# Advanced usage with multiple PDFs
parse_doc(
    pdf_files,
    output_dir="./output",
    backend="vlm-auto-engine",
    method="auto",
    lang="en",
    server_url=None  # Local processing
)
```

### Backend Examples
```python
# Default (Recommended) - Hybrid
parse_doc(doc_path_list, output_dir, backend="hybrid-auto-engine")

# CPU-friendly
parse_doc(doc_path_list, output_dir, backend="pipeline")

# High accuracy, local
parse_doc(doc_path_list, output_dir, backend="vlm-auto-engine")

# High accuracy, remote server
parse_doc(
    doc_path_list, 
    output_dir, 
    backend="vlm-http-client",
    server_url="http://127.0.0.1:30000"
)

# Hybrid with remote
parse_doc(
    doc_path_list,
    output_dir,
    backend="hybrid-http-client",
    server_url="http://127.0.0.1:30000"
)
```

---

## 7. PROJECT STRUCTURE & ORGANIZATION

### Directory Tree (Full)

```
MinerU/ (Root)
├── README.md                    # Main documentation (33.6 KB)
├── README_zh-CN.md              # Chinese documentation
├── LICENSE.md                   # AGPL-3.0 license (34.5 KB)
├── MinerU_CLA.md               # Contributor License Agreement
├── SECURITY.md                 # Security policy
├── pyproject.toml              # Package configuration
├── mineru.template.json        # Configuration template
├── update_version.py           # Version management
├── mkdocs.yml                  # Docs configuration
│
├── mineru/                     # Main package (2.9 MB)
│   ├── __init__.py
│   ├── version.py
│   │
│   ├── cli/                    # Command-line interfaces
│   │   ├── client.py           # Main CLI entry point (mineru command)
│   │   ├── common.py           # Shared CLI utilities (20.4 KB)
│   │   ├── fast_api.py         # REST API server (18.6 KB)
│   │   ├── gradio_app.py       # Web UI (Gradio) (21.8 KB)
│   │   ├── vlm_server.py       # VLM inference servers (1.9 KB)
│   │   └── models_download.py  # Model management CLI
│   │
│   ├── backend/                # Parsing backends
│   │   ├── __init__.py
│   │   │
│   │   ├── pipeline/           # Traditional ML pipeline
│   │   │   ├── pipeline_analyze.py              # Main analyzer
│   │   │   ├── model_init.py                   # Model initialization
│   │   │   ├── model_json_to_middle_json.py    # Data conversion
│   │   │   ├── pipeline_magic_model.py         # Model wrapper
│   │   │   ├── pipeline_middle_json_mkcontent.py # Output generation
│   │   │   ├── batch_analyze.py                # Batch processing
│   │   │   ├── para_split.py                   # Paragraph splitting
│   │   │   └── model_list.py                   # Model registry
│   │   │
│   │   ├── vlm/                # Vision-Language Model backend
│   │   │   ├── vlm_analyze.py              # VLM analyzer
│   │   │   ├── model_output_to_middle_json.py # Conversion
│   │   │   ├── vlm_middle_json_mkcontent.py   # Output generation
│   │   │   ├── vlm_magic_model.py         # Model wrapper
│   │   │   └── utils.py                   # VLM utilities
│   │   │
│   │   └── hybrid/             # Hybrid backend (Latest)
│   │       ├── hybrid_analyze.py                      # Hybrid analyzer
│   │       ├── hybrid_model_output_to_middle_json.py  # Conversion
│   │       └── (hybrid-specific utils)
│   │
│   ├── model/                  # Machine learning models (168 Python files)
│   │   ├── layout/             # Document layout detection
│   │   │   ├── doclayoutyolo.py    # YOLO-based layout detector
│   │   │   └── __init__.py
│   │   │
│   │   ├── ocr/                # Optical Character Recognition
│   │   │   ├── pytorch_paddle.py   # PaddleOCR with PyTorch
│   │   │   └── __init__.py
│   │   │
│   │   ├── mfr/                # Math Formula Recognition
│   │   │   ├── unimernet/      # UniMERNet models
│   │   │   │   └── unimernet_hf/
│   │   │   │       ├── modeling_unimernet.py
│   │   │   │       ├── unimer_mbart/
│   │   │   │       └── unimer_swin/
│   │   │   ├── utils.py
│   │   │   └── __init__.py
│   │   │
│   │   ├── mfd/                # Formula Detection
│   │   │   └── (formula detection models)
│   │   │
│   │   ├── table/              # Table Recognition
│   │   │   └── (table models)
│   │   │
│   │   ├── ori_cls/            # Image Orientation Classification
│   │   │   ├── paddle_ori_cls.py
│   │   │   └── __init__.py
│   │   │
│   │   ├── reading_order/      # Reading Order Determination
│   │   │   ├── layout_reader.py    # Reading order model
│   │   │   ├── xycut.py            # XY-cut algorithm
│   │   │   └── __init__.py
│   │   │
│   │   ├── vlm/                # Vision-Language Model interface
│   │   │   └── (VLM model definitions)
│   │   │
│   │   └── utils/              # Model utilities
│   │       └── (pytorchocr and other utilities)
│   │
│   ├── data/                   # Data I/O abstraction
│   │   ├── data_reader_writer.py   # Main I/O class
│   │   ├── io/                     # I/O backends
│   │   │   ├── base.py            # Base I/O classes
│   │   │   ├── http.py            # HTTP I/O
│   │   │   ├── s3.py              # S3 storage
│   │   │   └── __init__.py
│   │   ├── utils/                  # Data utilities
│   │   └── __init__.py
│   │
│   ├── utils/                  # 30+ utility modules
│   │   ├── cli_parser.py           # CLI argument parsing
│   │   ├── config_reader.py        # Configuration management
│   │   ├── format_utils.py         # Format conversions
│   │   ├── model_utils.py          # Model utilities (memory, VRAM)
│   │   ├── engine_utils.py         # Inference engine selection
│   │   ├── pdf_reader.py           # PDF reading
│   │   ├── pdf_classify.py         # PDF type classification (text vs OCR)
│   │   ├── pdf_image_tools.py      # PDF image extraction
│   │   ├── pdf_text_tool.py        # PDF text utilities
│   │   ├── ocr_utils.py            # OCR utilities
│   │   ├── draw_bbox.py            # Visualization (layout/span bounding boxes)
│   │   ├── block_sort.py           # Block sorting algorithms
│   │   ├── enum_class.py           # Enumeration definitions
│   │   ├── hash_utils.py           # Hash utilities
│   │   ├── span_pre_proc.py        # Span preprocessing
│   │   ├── span_block_fix.py       # Span block fixing
│   │   ├── guess_suffix_or_lang.py # Language/format detection
│   │   ├── table_merge.py          # Table merging (cross-page)
│   │   ├── cut_image.py            # Image cropping
│   │   ├── llm_aided.py            # LLM-based enhancements
│   │   ├── language.py             # Language utilities
│   │   ├── char_utils.py           # Character utilities
│   │   ├── run_async.py            # Async execution
│   │   ├── os_env_config.py        # Environment configuration
│   │   ├── check_sys_env.py        # System environment checking
│   │   ├── models_download_utils.py # Model downloading
│   │   ├── magic_model_utils.py    # Magic model utilities
│   │   └── __init__.py
│   │
│   └── resources/              # Pre-trained models & assets
│       └── fasttext-langdetect/
│
├── demo/                       # Working examples & demos
│   ├── demo.py                 # Complete example script (406 lines)
│   ├── pdfs/                   # Sample PDF files
│   │   ├── demo1.pdf
│   │   ├── demo2.pdf
│   │   ├── demo3.pdf
│   │   └── small_ocr.pdf
│   └── output/                 # Example outputs
│
├── docs/                       # Documentation
│   ├── README.md               # Docs index
│   ├── en/                     # English documentation
│   │   ├── (usage guides, API docs, etc.)
│   ├── zh/                     # Chinese documentation
│   ├── images/                 # Documentation images
│   └── chemical_knowledge_introduction/
│
├── projects/                   # Related projects
│   ├── README.md
│   ├── mcp/                    # Model Context Protocol
│   └── mineru_tianshu/         # Specialized version
│
├── docker/                     # Docker deployment
│   └── compose.yaml            # Docker Compose configuration
│
├── tests/                      # Test suite
│   └── unittest/
│       └── test_e2e.py
│
└── .github/                    # GitHub configuration
    ├── workflows/              # CI/CD pipelines
    └── ISSUE_TEMPLATE/
```

### File Statistics
- **Total Python Files**: 168
- **Main Package Size**: 2.9 MB
- **Total Commits**: 4,822

---

## 8. CONFIGURATION SYSTEM

**Configuration File Location**: `~/.mineru/mineru.json`

**Template File**: `mineru.template.json`

**Configuration Structure**:
```json
{
    "bucket_info": {
        "bucket-name": ["access_key", "secret_key", "endpoint"]
    },
    "latex-delimiter-config": {
        "display": {
            "left": "$$",
            "right": "$$"
        },
        "inline": {
            "left": "$",
            "right": "$"
        }
    },
    "llm-aided-config": {
        "title_aided": {
            "api_key": "your_api_key",
            "base_url": "https://dashscope.aliyuncs.com/compatible-mode/v1",
            "model": "qwen3-next-80b-a3b-instruct",
            "enable_thinking": false,
            "enable": false
        }
    },
    "models-dir": {
        "pipeline": "/path/to/pipeline/models",
        "vlm": "/path/to/vlm/models"
    },
    "config_version": "1.3.1"
}
```

**Key Configuration Options**:
- **Bucket Info**: S3/cloud storage credentials
- **LaTeX Delimiters**: Customize formula formatting in output
- **LLM-Aided**: Optional Qwen LLM for title generation
- **Model Directories**: Paths to pretrained models
- **Config Version**: Version tracking

---

## 9. SYSTEM REQUIREMENTS & DEPENDENCIES

### Python & Platform Support
- **Python**: 3.10, 3.11, 3.12, 3.13
- **Platforms**: Windows, Linux (2019+), macOS (14.0+)
- **Windows Note**: Python 3.13 not supported (Ray limitation)

### Core Dependencies
```
pytorch>=2.6.0,<3
transformers>=4.49.0,<5
opencv-python>=4.11.0.86
pillow>=11.0.0
numpy>=1.21.6
scikit-image>=0.25.0
openai>=1.70.0,<3
httpx, requests
pdfminer.six>=20251230
pypdfium2>=4.30.0
pypdf>=5.6.0
beautifulsoup4>=4.13.5
loguru>=0.7.2
click>=8.1.7
```

### Optional Dependencies by Platform
- **Linux**: vLLM>=0.10.1.1 (GPU acceleration)
- **Windows**: LMDeploy>=0.10.2 (GPU acceleration)
- **macOS**: MLX-VLM>=0.3.3 (Apple Silicon)

### API & Web UI
- FastAPI (REST API server)
- Gradio==5.49.1 (Web interface)
- Uvicorn (ASGI server)

### Model Dependencies
- YOLO models (DocLayout-YOLO)
- PaddleOCR
- UniMERNet
- RapidTable
- MinerU custom VLM models

---

## 10. OUTPUT FORMATS & EXAMPLES

### Output Directory Structure
```
output/
├── document_name/
│   ├── document_name.md           # Main output (Multimodal Markdown)
│   ├── document_name_middle.json  # Internal format (debugging)
│   ├── document_name_model.json   # Raw model output
│   ├── document_name_content_list.json  # Hierarchical structure
│   ├── document_name_origin.pdf   # Original PDF copy
│   ├── document_name_layout.pdf   # Layout visualization
│   ├── document_name_span.pdf     # Span visualization
│   └── images/
│       ├── image_001.png
│       ├── image_002.jpg
│       └── ...
```

### Markdown Output Variants

**1. MM_MD (Multimodal Markdown - Default)**
- Embeds images inline
- Preserves layout structure
- Includes tables as HTML
- Formulas as LaTeX

```markdown
# Document Title

![Image Description](images/image_001.png)

## Section 1
Text content with **bold** and *italic*.

| Header 1 | Header 2 |
|----------|----------|
| Cell 1   | Cell 2   |

$$ \LaTeX Formula $$

Inline formula: $x^2 + y^2 = z^2$
```

**2. Pure_MD (Text-only)**
- No embedded images
- Just text content
- Simplified formatting
- Tables as text

**3. JSONL_Markdown**
- Line-by-line JSON format
- Each element as JSON object
- Machine-readable structure

### JSON Outputs

**Content List Format**:
```json
{
  "title": "Document Title",
  "sections": [
    {
      "heading": "Section 1",
      "content": "Text content",
      "images": ["image_001.png"],
      "tables": [...],
      "formulas": [...]
    }
  ]
}
```

**Middle JSON Format**:
- Complete layout information
- Bounding boxes for all elements
- Span-level details
- OCR confidence scores
- Internal representation used by MinerU

### Visualization Outputs

**Layout PDF**:
- Colored bounding boxes around detected elements
- Element labels (Text, Title, Table, Image, etc.)
- Useful for verification

**Span PDF**:
- Character-level visualization
- Confidence scores
- OCR recognition details

---

## 11. KEY FEATURES & CAPABILITIES

### Content Extraction
- Headers/footers/page numbers removal
- Document structure preservation
- Semantic coherence maintenance
- Multi-column layout handling
- Complex layout reading order

### Format Support
**Input Formats**:
- PDF (primary)
- PNG, JPG, JPEG, JP2, WEBP, GIF, BMP (images)

**Output Formats**:
- Markdown (MM_MD, Pure_MD, JSONL variants)
- JSON (hierarchical, content lists)
- HTML (tables only)
- Intermediate formats (Middle JSON, Model JSON)

### Advanced Features
- **Formula Recognition**: Automatic LaTeX conversion
- **Table Extraction**: HTML table generation
- **Image Handling**: Extraction with descriptions
- **Multi-language OCR**: 109 language support
- **PDF Classification**: Automatic text vs. scanned detection
- **Reading Order**: AI-driven content ordering
- **Cross-Page Processing**: Table merging across pages
- **EXIF Handling**: Automatic image rotation correction

### Hardware Acceleration
- **NVIDIA CUDA**: GPU acceleration
- **NPU (CANN)**: Huawei Ascend support
- **Apple Silicon (MPS)**: macOS acceleration
- **Domestic Platforms**: Kunlunxin, Tecorigin, T-Head, METAX, Hygon, Enflame, MooreThreads, IluvatarCorex, Cambricon, Biren
- **CPU**: Pure CPU fallback support

---

## 12. COMMAND-LINE INTERFACE

**Main Command**: `mineru`

**Syntax**:
```bash
mineru -p <path> -o <output> [options]
```

**Core Options**:
```
-p, --path          Input PDF file or directory (required)
-o, --output        Output directory (required)
-b, --backend       Parsing backend [pipeline|vlm-auto-engine|
                    vlm-http-client|hybrid-auto-engine|
                    hybrid-http-client] (default: hybrid-auto-engine)
-m, --method        Parse method [auto|txt|ocr] (default: auto)
-l, --lang          Language code [ch|ch_server|ch_lite|en|korean|
                    japan|chinese_cht|ta|te|ka|th|el|latin|
                    arabic|east_slavic|cyrillic|devanagari]
                    (default: ch)
```

**Advanced Options**:
- `--start-page-id`: Start page number
- `--end-page-id`: End page number
- `--server-url`: Remote server URL (for HTTP backends)
- `--formula-enable`: Enable formula recognition (default: True)
- `--table-enable`: Enable table recognition (default: True)

**Other CLI Tools**:
- `mineru-models-download`: Download/manage models
- `mineru-api`: Start REST API server
- `mineru-gradio`: Start web UI
- `mineru-vllm-server`: Start vLLM inference server
- `mineru-lmdeploy-server`: Start LMDeploy server
- `mineru-openai-server`: Start OpenAI-compatible server

---

## 13. INTEGRATION EXAMPLES

### Python API Usage

```python
from demo.demo import parse_doc
from pathlib import Path

# Parse single PDF
pdf_path = Path("document.pdf")
parse_doc(
    [pdf_path],
    output_dir="./output",
    backend="hybrid-auto-engine",
    lang="en"
)

# Batch processing
pdfs = list(Path("./pdfs").glob("*.pdf"))
parse_doc(pdfs, "./output", backend="pipeline")

# Remote server
parse_doc(
    pdfs,
    "./output",
    backend="vlm-http-client",
    server_url="http://localhost:30000"
)
```

### REST API Usage

```bash
# Start API server
mineru-api

# Then use it
curl -X POST http://localhost:8000/parse \
  -F "file=@document.pdf" \
  -F "backend=hybrid-auto-engine"
```

### Web UI Usage

```bash
# Start Gradio interface
mineru-gradio

# Open http://localhost:7860 in browser
```

---

## 14. DEVELOPMENT & MAINTENANCE

**Repository Status**: Actively Maintained
- Last Commit: February 9, 2026
- Commit Frequency: Regular updates
- Issue Response: Active community engagement

**Version History** (Recent):
- 2026/02/06: v2.7.6 - Kunlunxin & Tecorigin support
- 2026/01/30: v2.7.4 - IluvatarCorex & Cambricon support
- 2026/01/23: v2.7.2 - Hygon, Enflame, MooreThreads support
- 2025/12/30: v2.7.0 - Hybrid backend, simplified installation

**Contributing**:
- Contributor License Agreement (CLA) required
- Active development on feature branches
- pytest-based testing framework
- Coverage reporting enabled

**Community**:
- Discord: https://discord.gg/Tdedn9GTXq
- WeChat: Community portal available
- DeepWiki: AI-assisted Q&A support

---

## 15. TECHNICAL INSIGHTS

### Key Architectural Decisions

1. **Multi-Backend Design**: Allows users to trade off accuracy, speed, and resources
2. **Decoupled Components**: Each model (layout, OCR, formula, table) independently upgradeable
3. **Hybrid Approach**: Intelligent combination of traditional ML + VLM
4. **Adaptive Processing**: Auto-detects PDF type and selects optimal method
5. **Flexible I/O**: Abstract data layer supports local, HTTP, S3

### Innovation Highlights

1. **VLM Integration**: State-of-the-art vision-language understanding
2. **Formula Recognition**: Specialized UniMERNet for mathematical content
3. **Cross-Page Intelligence**: Table merging and content ordering across pages
4. **International Support**: 109-language OCR coverage
5. **Hardware Diversity**: Support for 10+ domestic computing platforms
6. **Production-Ready**: API, Web UI, CLI all available

### Performance Characteristics

- **Accuracy**: Hybrid backend achieves best accuracy (based on OmniDocBench v1.5)
- **Speed**: Pipeline backend fastest; VLM backends slowest but most accurate
- **Memory**: Hybrid backend optimizes memory usage
- **Scalability**: Batch processing support for production use

---

## SUMMARY

MinerU represents a mature, well-engineered solution to document parsing. With 54,382 stars and active development, it's the industry-leading open-source PDF parsing tool. The architecture supports multiple backends allowing users to choose optimal balance of accuracy, speed, and resource consumption. The hybrid backend represents the latest advancement in PDF understanding technology.

**Best Use Cases**:
- LLM training data preparation
- RAG system document preprocessing
- Large-scale document digitization
- Research paper processing
- Scientific literature extraction
- Agentic workflow integration

**Key Advantages**:
- Production-ready code quality
- Multiple interface options (CLI, API, Web UI)
- Extensive language support
- Flexible backend selection
- Active community and development
- Comprehensive documentation

**File References**:
- Main analysis: `/Users/lalatendu/git_repo/sc-agent-skills-files/L7/mineru_analysis.md`
- Demo code: `/Users/lalatendu/git_repo/sc-agent-skills-files/cloned_repos/MinerU/demo/demo.py`
- Backend code: `/Users/lalatendu/git_repo/sc-agent-skills-files/cloned_repos/MinerU/mineru/backend/`
- Configuration: `/Users/lalatendu/git_repo/sc-agent-skills-files/cloned_repos/MinerU/mineru.template.json`

