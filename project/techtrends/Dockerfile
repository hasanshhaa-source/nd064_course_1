# Base image: Python 3.9.
# Note: the instructions mention Python 3.8, but requirements.txt pins Flask 3.1.0,
# which requires Python 3.9 or newer, so 3.9 is the closest version that works.
FROM python:3.9

# Folder inside the container where the app will live
WORKDIR /app

# Copy all the TechTrends files into the container
COPY . .

# Install the packages listed in requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

# Create the database with the pre-defined posts
RUN python init_db.py

# The app listens on port 3111
EXPOSE 3111

# Start the app when the container starts
CMD ["python", "app.py"]
