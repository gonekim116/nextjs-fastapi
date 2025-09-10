FROM python:3.12-bookworm

# Set the working directory
WORKDIR /app

# Update package list and install necessary tools
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Install uv using pip as a fallback (more reliable for corporate environments)
RUN pip install uv

# Ensure the installed binary is on the `PATH`
ENV PATH="/root/.local/bin:$PATH"

# Copy dependency files first to leverage Docker caching
COPY pyproject.toml uv.lock ./

# Install dependencies using uv
RUN uv sync --frozen

ENV PATH="/app/.venv/bin:$PATH"

# Copy the rest of the application code
COPY . .

# Expose the application port
EXPOSE 8000

# Command to run the application
CMD ["./start.sh"]