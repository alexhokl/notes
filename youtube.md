- [Chrome](#chrome)
____

# Chrome

##### To extract links from Watch Later list

- scroll to the end of the list first; only about 100 items load at a time, and
  the count logged should match the number of videos in the playlist

```js
arr = [];
document.querySelectorAll('yt-lockup-view-model a.ytLockupMetadataViewModelTitle, ytd-playlist-video-renderer a#video-title').forEach(a => {
  const id = new URL(a.href).searchParams.get('v');
  if (id) arr.push(`yt-dlp -f "bestvideo[ext=mp4]+bestaudio[ext=m4a]/mp4" "https://www.youtube.com/watch?v=${id}"`);
});
console.log(arr.length);
copy(arr.join('\n'));
```
