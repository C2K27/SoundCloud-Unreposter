// ==UserScript==
// @name         SoundCloud_Reposter
// @namespace    https://github.com/c2k27
// @description  Automatically unreposts all SoundCloud reposts
// @author       C2K27
// @version      3.1
// @match        https://soundcloud.com/*/reposts
// @require      https://code.jquery.com/jquery-3.5.1.min.js
// ==/UserScript==

var $ = window.jQuery;
var interval = 600;

$(window).on("load", function () {
    console.log("sc_unrepost running.");
    step();
});

function step() {
    var repostButton = $("button.sc-button-repost.sc-button-selected:visible").first();

    if (repostButton.length === 0) {
        window.scrollBy(0, 800);
        setTimeout(step, interval);
        return;
    }

    repostButton.click();

    setTimeout(function () {
        var deleteButton = $("button").filter(function () {
            return $(this).text().trim() === "Delete repost";
        }).first();

        if (deleteButton.length === 0) {
            setTimeout(step, interval);
            return;
        }

        deleteButton.click();

        setTimeout(step, interval);
    }, 300);
}
