

```
winget install Gyan.FFmpeg.Shared
```


``` Powershell
$extensions = @("*.mp4", "*.mkv", "*.avi", "*.mov", "*.m4v", "*.webm")

$files = foreach ($ext in $extensions) {
    Get-ChildItem -Path . -Filter $ext -File -Recurse
}

$results = foreach ($file in $files) {

    $json = & ffprobe `
        -v quiet `
        -print_format json `
        -show_format `
        -show_streams `
        "$($file.FullName)" | ConvertFrom-Json

    $video = $json.streams | Where-Object { $_.codec_type -eq "video" } | Select-Object -First 1
    $audio = $json.streams | Where-Object { $_.codec_type -eq "audio" } | Select-Object -First 1

    [PSCustomObject]@{
        Size_MB       = [math]::Round($file.Length / 1MB, 1)
        Duration_min  = [math]::Round([double]$json.format.duration / 60, 1)

        Video_Codec   = $video.codec_name
        Width         = $video.width
        Height        = $video.height
        FPS           = if ($video.r_frame_rate) {
                            $parts = $video.r_frame_rate -split '/'
                            [math]::Round(([double]$parts[0] / [double]$parts[1]), 2)
                         } else { $null }

        Video_Mbps    = if ($video.bit_rate) {
                            [math]::Round([double]$video.bit_rate / 1000000, 3)
                         } else { $null }

        Bit_Depth     = $video.bits_per_raw_sample
        Pixel_Format  = $video.pix_fmt

        Audio_Codec   = $audio.codec_name
        Audio_kbps    = if ($audio.bit_rate) {
                            [math]::Round([double]$audio.bit_rate / 1000, 0)
                         } else { $null }

        File_Bitrate_Mbps = if ($json.format.bit_rate) {
                                [math]::Round([double]$json.format.bit_rate / 1000000, 3)
                            } else { $null }
    }
}

$results | Export-Csv -Path ".\video-analysis.csv" -NoTypeInformation -Encoding UTF8

$results | Format-Table -AutoSize

Write-Host ""
Write-Host "Results saved to video-analysis.csv"
```


***

# Splitting videos in sub folders by resolution


``` Powershell
# categorize-videos.ps1
#
# Categories:
#   1080p = video height >= 1000
#   720p  = video height >= 650 and < 1000
#   Other = video height < 650
#
# The script MOVES videos into subfolders.
# First run is DRY RUN: nothing is moved.
# Change $DryRun = $false after checking the results.

$DryRun = $false

$extensions = @(
    "*.mp4",
    "*.mkv",
    "*.avi",
    "*.mov",
    "*.m4v",
    "*.webm",
    "*.ts",
    "*.m2ts"
)

$root = $PWD.Path

$folders = @{
    "1080p" = Join-Path $root "1080p"
    "720p"  = Join-Path $root "720p"
    "Other" = Join-Path $root "Other"
}

# ------------------------------------------------------------
# Check ffprobe
# ------------------------------------------------------------

try {
    $null = Get-Command ffprobe -ErrorAction Stop
}
catch {
    Write-Host ""
    Write-Host "ERROR: ffprobe was not found." -ForegroundColor Red
    Write-Host "Make sure FFmpeg is installed and ffprobe is in your PATH."
    Write-Host ""
    exit 1
}

# ------------------------------------------------------------
# Find videos in the current folder ONLY
# ------------------------------------------------------------

$files = foreach ($ext in $extensions) {
    Get-ChildItem -Path $root -Filter $ext -File -ErrorAction SilentlyContinue
}

if ($files.Count -eq 0) {
    Write-Host "No video files found in:"
    Write-Host $root
    exit 0
}

Write-Host ""
Write-Host "Found $($files.Count) video(s)." -ForegroundColor Cyan
Write-Host "Source folder: $root"
Write-Host ""

if ($DryRun) {
    Write-Host "***** DRY RUN *****" -ForegroundColor Yellow
    Write-Host "Nothing will be moved."
    Write-Host ""
}

# ------------------------------------------------------------
# Create destination folders
# ------------------------------------------------------------

if (-not $DryRun) {
    foreach ($folder in $folders.Values) {
        if (-not (Test-Path -LiteralPath $folder)) {
            New-Item -ItemType Directory -Path $folder | Out-Null
        }
    }
}

# ------------------------------------------------------------
# Counters
# ------------------------------------------------------------

$count1080 = 0
$count720  = 0
$countOther = 0
$countError = 0

# ------------------------------------------------------------
# Analyze each file
# ------------------------------------------------------------

foreach ($file in $files) {

    Write-Host "Analyzing: $($file.Name)"

    try {

        $jsonText = & ffprobe `
            -v quiet `
            -print_format json `
            -show_streams `
            -select_streams v:0 `
            "$($file.FullName)" 2>$null

        if (-not $jsonText) {
            throw "ffprobe returned no information"
        }

        $json = $jsonText | ConvertFrom-Json

        $video = $json.streams | Select-Object -First 1

        if (-not $video) {
            throw "No video stream detected"
        }

        $width  = [int]$video.width
        $height = [int]$video.height

        # ----------------------------------------------------
        # Classification
        # ----------------------------------------------------

        if ($height -ge 1000) {

            $category = "1080p"
            $destination = $folders["1080p"]
            $count1080++

        }
        elseif ($height -ge 650) {

            $category = "720p"
            $destination = $folders["720p"]
            $count720++

        }
        else {

            $category = "Other"
            $destination = $folders["Other"]
            $countOther++
        }

        Write-Host "  ${width}x${height} -> $category"

        # ----------------------------------------------------
        # Move
        # ----------------------------------------------------

        if (-not $DryRun) {

            $target = Join-Path $destination $file.Name

            # Prevent accidental overwrite
            if (Test-Path -LiteralPath $target) {

                Write-Host "  WARNING: destination already exists." -ForegroundColor Yellow
                Write-Host "  Skipping: $($file.Name)"
                continue
            }

            Move-Item `
                -LiteralPath $file.FullName `
                -Destination $target
        }

    }
    catch {

        $countError++

        Write-Host "  ERROR: $($_.Exception.Message)" -ForegroundColor Red
    }

    Write-Host ""
}

# ------------------------------------------------------------
# Summary
# ------------------------------------------------------------

Write-Host "========================================"
Write-Host "SUMMARY"
Write-Host "========================================"

Write-Host "1080p : $count1080"
Write-Host "720p  : $count720"
Write-Host "Other : $countOther"
Write-Host "Errors: $countError"
Write-Host ""

if ($DryRun) {

    Write-Host "DRY RUN COMPLETE." -ForegroundColor Yellow
    Write-Host ""
    Write-Host "If the classification looks correct, edit this script:"
    Write-Host ""
    Write-Host '    $DryRun = $false' -ForegroundColor Cyan
    Write-Host ""
    Write-Host "Then run it again to actually move the files."

}
else {

    Write-Host "Files have been categorized and moved." -ForegroundColor Green
}
```
