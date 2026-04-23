# Inventory DB Visualization

A MongoDB-based inventory management dashboard that visualizes stock analysis data.

## Features
- Monthly sales trend
- Top 10 best-selling products
- Country-wise revenue
- Current stock vs reorder level
- Fast-moving products
- Interactive Gradio dashboard

## Setup

1. Install dependencies:
```bash
pip install pymongo plotly dash dash-bootstrap-components gradio pandas matplotlib
```

2. Set your MongoDB connection URI as an environment variable:
```bash
export MONGO_URI="your_mongodb_atlas_connection_string"
```

3. Run the notebook or the Python script.

## Files
- `DBVisualization.ipynb` - Jupyter Notebook with full analysis and visualizations
- `dbvisualization.py` - Python script version
