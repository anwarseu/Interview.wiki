# Cherry Pick 
ধরেন অনেক সময় আমাদের যদি কোন Bug আসে তাহলে আমরা প্রথমে master branch এই কাজ শুরু করে দেই এবং যদি আমরা master এ commit করে ফেলি যেমনঃ 
1. git add  .
2. git commit -m "----" 
এখন এই সমস্যা সমাধানের জন্যে আমাদের যা করতে হবে। 
1. git checkout -b "new_branch" origin master [নতুন branch create করলাম master থেকে]
তারপর আমরা আবার master branch এ যাবো যেখানে আমরা ভূলে commit করে ছিলাম। 
1. git checkout master 
2. git log [এখান থেকে last commit ID টা copy করে নিবো]
3. git checkout new_branch
4. git cherry-pick [commit ID] দিবো এখানে 
* একটা commit back এ যদি যেতে চাই :
* git reset --hard HEAD~1

# Rebase
মনে করি, remote কিছু code change হয়েছে যা আমার local এ নাই এমতাবস্থায় যদি আমি কোন কিছু push করতে চাই তাহলে error show করবে। 
সেক্ষেত্রে আমরা Rebase ব্যবহার করতে পারি। 
1. git pull --rebase origin master
তারপর git commit করে, 
git push করতে হবে।  