---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

layout: default
---

{%- assign mp3s = site.static_files | where: "mp3", true -%}
{%- assign mp3Count = mp3s | size -%}

<div class="intro">
    <p>
    You've always wanted to say it out loud but never had the courage. 
    Confess here, anonymously and without fear of judgement.
    </p>
    <p>
    Call toll-free at <a href="tel:1-844-531-1664">1-844-531-1664</a> and let it all out. 
    Newly received confessions are published at the start of each day.
    </p>
    <p class="footer">
    By dialing this number you consent to allowing a recording of your confesssion to be published on this website. With the exception of your phone number your personal data is neither collected nor retained by this service, and is never shared with third parties or published on this website.
    </p>
</div>

<div class="entry-container">
<div class="entry-header gothic">Bear Witness!</div>


{% assign sortedAudio = "" | split: "" %}

{% for audio in site.data.audio %}
    {% assign audioData = audio[1] %}
    {% assign sortKey = audioData.dateCreated | date: "%s" %}
    {% assign sortedItem = sortKey | append: "|" | append: audio[0] %}
    {% assign sortedAudio = sortedAudio | push: sortedItem %}
{% endfor %}

{% assign sortedAudio = sortedAudio | sort | reverse %}

{% for item in sortedAudio %}
    {% assign audioKey = item | split: "|" | last %}
    {% assign audioData = site.data.audio[audioKey] %}

    {% assign mediaPath = "audio/mp3/" | append: audioData.filename %}
    {% assign mediaPathExists = "/audio/mp3/" | append: audioData.filename %}
    {% assign fileExists = site.static_files | where: "path", mediaPathExists | first %}

    {% if fileExists %}
        <div class="entry">
            <figure class="audio-figure">
                <audio controls src="{{ mediaPath }}" class="audio-player">
                    <a href="{{ mediaPath }}">Download audio</a>
                </audio>
            </figure>
            <hr />
            <span class="recordingDate">{{ audioData.dateCreated | date: "%D" }}</span>
            <span class="reportLink"><a href="mailto:ianl4d+confessor@gmail.com?subject=Report on {{ audioKey }}">Report this confession</a></span>
        </div>
    {% endif %}
{% endfor %}


</div>

