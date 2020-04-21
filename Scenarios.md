# Common ways to use PSRadarr

## Get all movies in your library

```PowerShell
$AllMovies = Get-RadarrMovie
```

## Search for movie Unorthodox

```PowerShell
Find-RadarrMovie -SearchMethod "Name" -SearchValue "The Unorthodox"

<#

title                 : The Unorthodox
alternativeTitles     : {}
secondaryYearSourceId : 0
sortTitle             : unorthodox
sizeOnDisk            : 0
status                : released
overview              : The year is 1983 and Yaakov Cohen, the owner of a Jerusalem printing press, is tired from being pushed around. It seems that he was born on 
                        the wrong side, with the wrong family name and in a moment's decision he decides to establish a Sephardic-ultra-Orthodox list that will run 
                        to the Jerusalem municipality. He gathers two friends, and together they improvise a campaign - no means, no connections, no money, but with 
                        much rage, passion and a sense of justice.
inCinemas             : 7/26/2018 12:00:00 AM
images                : {@{coverType=poster; url=http://image.tmdb.org/t/p/original/6m3LiG5jBUAfSBB5E0IBtiKB8RG.jpg}}
downloaded            : False
remotePoster          : http://image.tmdb.org/t/p/original/6m3LiG5jBUAfSBB5E0IBtiKB8RG.jpg
year                  : 2018
hasFile               : False
profileId             : 0
pathState             : dynamic
monitored             : False
minimumAvailability   : tba
isAvailable           : True
folderName            : 
runtime               : 0
tmdbId                : 508587
titleSlug             : the-unorthodox-508587
genres                : {}
tags                  : {}
added                 : 1/1/0001 12:00:00 AM
ratings               : @{votes=1; value=5}
qualityProfileId      : 0

#>

```

## List your Radarr Profiles

```PowerShell
Get-RadarrProfile | Select-object -Property Name,ID

<#

name            id
----            --
Any              1
HD-720p          3
HD - 720p/1080p  6

#>
```

## Add Solo: A Star Wars Story to Radarr, use "Any" Radarr Profile from previous section, flag as "monitored" and start searching for it immediately

```PowerShell
$MovieResults = Find-RadarrMovie -SearchMethod "Name" -SearchValue "Solo: A Star Wars Story"

$Splat = @{
    SearchResults = $MovieResults
    Monitored = $true
    SearchForMovie = $true
    ProfileID = "1"
}

Add-RadarrMovie @Splat

```

## Sync source library with destination library, search for the movies, add them as monitored, set destination profile to 5, and only sync the first 50 results (if applicable)

```PowerShell

Set-RadarrConfig -URL "http://radarr.domain.local:7878/api" -API "12345"

$non4kmovies = Get-RadarrMovie

Set-RadarrConfig -URL "http://radarr4k.domain.local:7878/api" -API "54321"

$4kmovies = Get-RadarrMovie

Sync-RadarrInstance -Source $non4kmovies -Destination $4kmovies -DestinationProfileID "5" -Max 50 -Monitored -SearchForMovie

```