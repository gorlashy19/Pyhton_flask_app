# Base image
FROM python:3.11-slim

#Set the working directory inside the container
WORKDIR /app

# Copy the requirement file
COPY requirements.txt .

# Install the project dependicies
RUN pip install -r requirements.txt

# Copy the application code into the container
COPY . .

# Expose the port th flask application will be listning on 
EXPOSE 5000

# Set environment variables, if necessary
# ENV MY_ENV_VAR=value

# Run the Flask application
CMD ["python", "app.py"] 
