# Use the official lightweight Python image.
FROM python:3.11-slim

# Allow statements and log messages to immediately appear in the logs
ENV PYTHONUNBUFFERED=1
ENV PORT=8080

# Set the working directory
WORKDIR /app

# Copy requirements and install dependencies first (for layer caching)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy the rest of the application code
COPY . .

# Expose the port Cloud Run will use
EXPOSE 8080

# Start the FastAPI server. Use exec form with sh -c to allow $PORT expansion.
CMD exec uvicorn main:app --host 0.0.0.0 --port $PORT
