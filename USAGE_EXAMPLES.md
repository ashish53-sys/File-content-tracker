# Usage Examples - File Content Tracker

This document provides practical examples of how to use the File Content Tracker.

## Basic Setup and Usage

### 1. Initial Setup

```bash
# Clone the repository
git clone https://github.com/ashish53-sys/File-content-tracker.git
cd File-content-tracker

# Install dependencies
pip install -r requirements.txt

# Start the tracker
python tracker.py
```

**Expected Output:**
```
================================================================================
File Content Tracker
================================================================================
Monitoring: testfile.txt
Log file: logs.txt
Hash algorithm: md5
Poll interval: 1 second(s)

Press Ctrl+C to stop tracking...
================================================================================

✓ Initialized file tracker for: testfile.txt
✓ Initial hash (md5): 5d41402abc4b2a76b9719d911017c592
```

### 2. Making Changes to Tracked File

**Terminal 1 (Running Tracker):**
```
[2026-04-28 10:30:45] ✓ Content changed!
  New hash: 8f14e45fceea167a5a36dedd4bea2543
```

**Terminal 2 (Editing File):**
```bash
# Method 1: Using echo
echo "New content" >> testfile.txt

# Method 2: Using a text editor
nano testfile.txt
# (Make changes and save)

# Method 3: Using Python
python3 << 'EOF'
with open("testfile.txt", "a") as f:
    f.write("More changes\n")
EOF
```

**logs.txt After Changes:**
```
2026-04-28 10:30:12.654321 - Tracker started
2026-04-28 10:30:45.123456 - File content updated - New hash: 8f14e45fceea167a5a36dedd4bea2543
2026-04-28 10:31:20.987654 - File content updated - New hash: 3b2e8f6b4a9c1d7e5f2a8b3c9d4e1f6a
```

## Advanced Examples

### Example 1: Monitoring Different File

**Option A: Modify the script directly**
```python
# In tracker.py, change:
FILE_TO_TRACK = "myfile.txt"
```

**Option B: Create a wrapper script**
```python
# monitor_multiple.py
import tracker

files = ["file1.txt", "file2.txt", "file3.txt"]
for file in files:
    tracker.FILE_TO_TRACK = file
    # Note: Would need to modify tracker for true multi-file support
```

### Example 2: Analyzing Logs

```bash
# Count total changes
wc -l logs.txt

# Show only changes (ignore headers)
grep "File content updated" logs.txt

# Filter changes in a specific time range
grep "2026-04-28 10:" logs.txt

# Get latest 5 changes
tail -5 logs.txt

# Search for errors
grep "Error" logs.txt

# Show summary
grep "File content updated" logs.txt | wc -l
```

### Example 3: Continuous Monitoring with Logging

```bash
# Run tracker and pipe output to file
python tracker.py > console_log.txt 2>&1 &

# Check status
ps aux | grep tracker.py

# View live logs
tail -f logs.txt

# Kill the process
pkill -f tracker.py
```

### Example 4: Testing File Change Detection

```bash
# Terminal 1: Start tracker
python tracker.py

# Terminal 2: Run test script
python3 << 'EOF'
import time

# Test 1: Single modification
print("Test 1: Adding content...")
with open("testfile.txt", "a") as f:
    f.write("Change 1\n")
time.sleep(2)

# Test 2: Multiple rapid changes
print("Test 2: Rapid changes...")
for i in range(3):
    with open("testfile.txt", "a") as f:
        f.write(f"Change {i+2}\n")
    time.sleep(1)

# Test 3: Replace entire content
print("Test 3: Replace content...")
with open("testfile.txt", "w") as f:
    f.write("Completely new content\n")
time.sleep(2)

print("Tests complete!")
EOF
```

**Expected Tracker Output:**
```
[2026-04-28 10:40:01] ✓ Content changed!
  New hash: abc123def456...

[2026-04-28 10:40:05] ✓ Content changed!
  New hash: xyz789uvw012...

[2026-04-28 10:40:06] ✓ Content changed!
  New hash: 111222333444...

[2026-04-28 10:40:07] ✓ Content changed!
  New hash: 555666777888...

[2026-04-28 10:40:10] ✓ Content changed!
  New hash: 999aaa000bbb...
```

### Example 5: Using with External Tools

**Integration with other tools:**

```bash
# Monitor and notify on change (using notify-send on Linux)
while python tracker.py; do
    notify-send "File change detected!" "testfile.txt was modified"
done

# Monitor and email on change
# (Requires ENABLE_EMAIL_NOTIFICATIONS in config.py)

# Monitor and backup on change
python tracker.py && cp testfile.txt testfile.txt.backup
```

### Example 6: Hash Comparison Script

```python
# verify_integrity.py
import hashlib

def verify_file_hash(filepath, expected_hash, algorithm="md5"):
    """Verify if file hash matches expected value"""
    hash_obj = hashlib.new(algorithm)
    with open(filepath, 'rb') as f:
        for chunk in iter(lambda: f.read(8192), b''):
            hash_obj.update(chunk)
    
    actual_hash = hash_obj.hexdigest()
    return actual_hash == expected_hash

# Usage
if verify_file_hash("testfile.txt", "abc123def456"):
    print("✓ File integrity verified")
else:
    print("✗ File has been modified")
```

## Performance Tips

### 1. Minimize Hash Computation Time
```python
# For large files, use MD5 (faster than SHA256)
HASH_ALGORITHM = "md5"

# For security-critical files, use SHA256
HASH_ALGORITHM = "sha256"
```

### 2. Optimize Polling Interval
```python
# For frequently changing files, use shorter interval
POLL_INTERVAL = 0.5  # 500ms

# For infrequently changing files, use longer interval
POLL_INTERVAL = 5    # 5 seconds
```

### 3. Handle Large Files
```python
# The tracker reads files in 8KB chunks to handle large files efficiently
# For files > 100MB, consider SHA1 instead of SHA256
```

## Troubleshooting Examples

### Issue: No changes detected

```bash
# Check if tracker is running
ps aux | grep tracker.py

# Verify file exists
ls -la testfile.txt

# Check file permissions
stat testfile.txt

# Manually verify hash
python3 << 'EOF'
import hashlib
with open("testfile.txt", "rb") as f:
    print(hashlib.md5(f.read()).hexdigest())
EOF
```

### Issue: Excessive logging

```bash
# Check log file size
ls -lh logs.txt

# Archive old logs
mv logs.txt logs.txt.old

# View only recent entries
tail -20 logs.txt
```

### Issue: Performance problems

```bash
# Increase polling interval in config.py
POLL_INTERVAL = 5

# Use faster hash algorithm
HASH_ALGORITHM = "md5"

# Check CPU and memory usage
top -p $(pgrep -f tracker.py)
```

## Integration Examples

### Example: CI/CD Pipeline Integration

```yaml
# .github/workflows/monitor-changes.yml
name: Monitor File Changes
on: [push, pull_request]

jobs:
  track:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Set up Python
        uses: actions/setup-python@v2
        with:
          python-version: '3.9'
      - name: Install dependencies
        run: pip install -r requirements.txt
      - name: Run tracker
        run: python tracker.py &
```

---

**Last Updated:** 2026-04-28
