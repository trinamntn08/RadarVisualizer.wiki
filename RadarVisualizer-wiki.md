Welcome to the RadarVisualizer wiki!


# Radar Data Structure Guide

## Overview

The radar data structure is designed to encapsulate information related to radar messages, specifically for visualizing radar data in applications. This structure includes details such as azimuth angles and intensity values, which are crucial for rendering radar visuals effectively.

## RadarMessage Structure

### Definition

The `RadarMessage` struct is the core data structure used in the radar visualization project. It contains the following members:

```cpp
struct RadarMessage
{
    float startAzimuth;        // Starting angle of the radar line
    float endAzimuth;          // Ending angle of the radar line
    std::vector<float> intensity; // Intensity values for the radar line (normalized between 0 and 1)

    float getAngle() const;    // Method to calculate the average angle of the radar line
    static RadarMessage createRandom(uint32_t lineIndex, float angleStep, uint32_t nbrCells); // Static method to generate random data
};
