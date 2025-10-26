## Overview

This directory contains a reformulation of the S0 Pitch Builder as a Claude Skill rather than a Claude Code project making it a composable component in a more robust future AI manager. 

## Modifications to the system prompt

A handful of modifications were made to the system prompt captured in Claude.md (SKILL.md in the skill-reformulation):

- Strengthens VC audit by pulling questions directly into the main file 
- Added edge cases for recommending a harder pivot
- Added troubleshooting section for common stuck points
- Expanded coaching questions
- Added success indicators for the coach

## Skill installation
1. Zip the contents of a skill folder 
2. In Claude Chat: navigate to Settings -> Capabilities -> Upload skill and upload the zip file
