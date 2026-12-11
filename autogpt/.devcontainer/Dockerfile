# Use an official Python base image from the Docker Hub
FROM python:3.15@sha256:bdfdb96fcbc6b7c628ed3da5ff71be311ff4c80babe1a1c1099298380f53b836

# Install browsers
RUN apt-get update && apt-get install -y \
    chromium-driver firefox-esr \
    ca-certificates

# Install utilities
RUN apt-get install -y curl jq wget git

# Declare working directory
WORKDIR /workspace/AutoGPT
