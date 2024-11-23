# VidKit Examples

This page contains practical examples of using VidKit for various video generation scenarios. Each example includes a complete configuration and explanation.

## Basic Examples

### 1. Simple Text Video
Create a video with animated text on a colored background:

```json
{
    "duration": 5,
    "width": 1920,
    "height": 1080,
    "background_color": "#1a1a1a",
    "elements": [
        {
            "type": "text",
            "text": "Hello World!",
            "font_size": 72,
            "color": "#ffffff",
            "position": "center",
            "animations": [
                {
                    "type": "fade_in",
                    "start_time": 0,
                    "duration": 1
                },
                {
                    "type": "fade_out",
                    "start_time": 4,
                    "duration": 1
                }
            ]
        }
    ]
}
```

### 2. Image Slideshow
Create a slideshow with smooth transitions between images:

```json
{
    "duration": 10,
    "width": 1920,
    "height": 1080,
    "background_color": "#000000",
    "elements": [
        {
            "type": "image",
            "path": "images/slide1.jpg",
            "position": "center",
            "fit": "cover",
            "animations": [
                {
                    "type": "fade_in",
                    "start_time": 0,
                    "duration": 1
                },
                {
                    "type": "fade_out",
                    "start_time": 3,
                    "duration": 1
                }
            ]
        },
        {
            "type": "image",
            "path": "images/slide2.jpg",
            "position": "center",
            "fit": "cover",
            "animations": [
                {
                    "type": "fade_in",
                    "start_time": 3,
                    "duration": 1
                },
                {
                    "type": "fade_out",
                    "start_time": 6,
                    "duration": 1
                }
            ]
        },
        {
            "type": "image",
            "path": "images/slide3.jpg",
            "position": "center",
            "fit": "cover",
            "animations": [
                {
                    "type": "fade_in",
                    "start_time": 6,
                    "duration": 1
                },
                {
                    "type": "fade_out",
                    "start_time": 9,
                    "duration": 1
                }
            ]
        }
    ]
}
```

## Advanced Examples

### 3. Social Media Story
Create an engaging social media story with text overlays and background music:

```json
{
    "duration": 15,
    "width": 1080,
    "height": 1920,
    "background_color": "#000000",
    "audio": {
        "path": "audio/background_music.mp3",
        "volume": 0.5,
        "fade_in": 1,
        "fade_out": 1
    },
    "elements": [
        {
            "type": "image",
            "path": "images/background.jpg",
            "position": "center",
            "fit": "cover",
            "animations": [
                {
                    "type": "ken_burns",
                    "start_time": 0,
                    "duration": 15,
                    "zoom": 1.2
                }
            ]
        },
        {
            "type": "text",
            "text": "Summer Collection 2024",
            "font_size": 64,
            "color": "#ffffff",
            "position": {
                "x": "center",
                "y": 200
            },
            "animations": [
                {
                    "type": "slide_in",
                    "start_time": 1,
                    "duration": 1,
                    "direction": "left"
                }
            ]
        },
        {
            "type": "text",
            "text": "Available Now",
            "font_size": 48,
            "color": "#ffffff",
            "position": {
                "x": "center",
                "y": 300
            },
            "animations": [
                {
                    "type": "slide_in",
                    "start_time": 2,
                    "duration": 1,
                    "direction": "right"
                }
            ]
        }
    ]
}
```

### 4. Tutorial Video
Create an educational tutorial video with multiple scenes and transitions:

```json
{
    "duration": 20,
    "width": 1920,
    "height": 1080,
    "background_color": "#f5f5f5",
    "scenes": [
        {
            "duration": 5,
            "elements": [
                {
                    "type": "text",
                    "text": "How to Use VidKit",
                    "font_size": 72,
                    "color": "#333333",
                    "position": "center",
                    "animations": [
                        {
                            "type": "fade_in",
                            "start_time": 0,
                            "duration": 1
                        }
                    ]
                }
            ]
        },
        {
            "duration": 7,
            "elements": [
                {
                    "type": "image",
                    "path": "images/code_example.png",
                    "position": {
                        "x": "center",
                        "y": 300
                    },
                    "width": 800,
                    "animations": [
                        {
                            "type": "fade_in",
                            "start_time": 0,
                            "duration": 1
                        }
                    ]
                },
                {
                    "type": "text",
                    "text": "1. Write Your Configuration",
                    "font_size": 48,
                    "color": "#333333",
                    "position": {
                        "x": "center",
                        "y": 100
                    }
                }
            ]
        },
        {
            "duration": 8,
            "elements": [
                {
                    "type": "video",
                    "path": "videos/demo.mp4",
                    "position": "center",
                    "fit": "contain",
                    "animations": [
                        {
                            "type": "fade_in",
                            "start_time": 0,
                            "duration": 1
                        }
                    ]
                },
                {
                    "type": "text",
                    "text": "2. Generate Your Video",
                    "font_size": 48,
                    "color": "#333333",
                    "position": {
                        "x": "center",
                        "y": 100
                    }
                }
            ]
        }
    ]
}
```

## Tips and Best Practices

1. **File Organization**: Keep your media files (images, audio, videos) in separate directories for better organization.
2. **Performance**: For better performance, optimize your media files before using them in VidKit:
   - Compress images to the target resolution
   - Convert audio to MP3 format
   - Use H.264 encoded videos for clips
3. **Testing**: Start with shorter duration videos while testing your configurations to speed up the development process.
4. **Reusability**: Create template configurations for common video types and modify them as needed.

## Code Examples

Here's how to use these configurations in your Python code:

```python
from vidkit import renderVideo

# Load your configuration
with open('config.json', 'r') as f:
    config = json.load(f)

# Generate the video
video = renderVideo(config)

# Save the video
video.write_videofile("output.mp4", codec='libx264', fps=30)
```

## Additional Resources

- Check out our [Configuration Reference](Configuration-Reference) for detailed information about all available options
- Visit our [Troubleshooting](Troubleshooting) guide if you encounter any issues
- Join our [GitHub Discussions](https://github.com/SpyC0der77/vidkit/discussions) to share your examples with the community
