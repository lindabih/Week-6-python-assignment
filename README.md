# Week-6-python-assignment
WK6 python assignment
import requests
import os
from urllib.parse import urlparse
import hashlib

def fetch_image(url, downloaded_hashes):
    try:
        # Create directory if it doesn't exist
        os.makedirs("Fetched_Images", exist_ok=True)

        # Fetch the image
        response = requests.get(url, timeout=10)
        response.raise_for_status()  # Raise exception for bad status codes

        # Check Content-Type header to confirm it's an image
        content_type = response.headers.get("Content-Type", "")
        if not content_type.startswith("image/"):
            print(f"✗ Skipping {url} (not an image, Content-Type: {content_type})")
            return

        # Extract filename from URL or generate one
        parsed_url = urlparse(url)
        filename = os.path.basename(parsed_url.path)
        if not filename:
            filename = "downloaded_image.jpg"

        filepath = os.path.join("Fetched_Images", filename)

        # Check for duplicates by hashing the content
        file_hash = hashlib.sha256(response.content).hexdigest()
        if file_hash in downloaded_hashes:
            print(f"✗ Duplicate image skipped: {filename}")
            return
        downloaded_hashes.add(file_hash)

        # Save the image in binary mode
        with open(filepath, "wb") as f:
            f.write(response.content)

        print(f"✓ Successfully fetched: {filename}")
        print(f"✓ Image saved to {filepath}")

    except requests.exceptions.RequestException as e:
        print(f"✗ Connection error for {url}: {e}")
    except Exception as e:
        print(f"✗ An error occurred for {url}: {e}")


def main():
    print("Welcome to the Ubuntu Image Fetcher")
    print("A tool for mindfully collecting images from the web\n")

    # Get URLs from user (can handle multiple, separated by spaces)
    urls = input("Please enter one or more image URLs (separated by spaces): ").split()

    if not urls:
        print("✗ No URL provided. Exiting.")
        return

    downloaded_hashes = set()

    for url in urls:
        fetch_image(url, downloaded_hashes)

    print("\nConnection strengthened. Community enriched.")


if __name__ == "__main__":
    main()

