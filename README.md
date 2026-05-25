# FORENSICAI: Digital Forensics Analysis

Automated forensic image analysis and evidence timeline reconstruction platform.

## Features

- Automated artifact extraction from disk images
- - Registry, file, and prefetch artifact analysis
  - - Forensic timeline reconstruction
    - - Narrative forensic report generation
      - - APT activity detection
        - - Chain of custody tracking
         
          - ## Quick Start
         
          - ```python
            from src.forensics import ForensicsAnalyzer

            analyzer = ForensicsAnalyzer("evidence.raw")
            artifacts = analyzer.extract_artifacts()
            timeline = analyzer.build_timeline()
            report = analyzer.generate_report()
            ```

            ## Example Output

            ```
            Forensic Timeline:
              2024-01-15 08:14:32 - Malware execution detected
              2024-01-15 08:15:00 - Registry modification (persistence)
              2024-01-15 08:16:00 - C2 network connection established
            ```

            ## Running Tests

            ```bash
            pytest tests/ -v --cov=src
            ```

            ## License

            MIT License
            
