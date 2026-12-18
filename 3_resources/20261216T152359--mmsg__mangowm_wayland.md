+++
title      = "mmsg"
date       = 2026-12-16T15:23:59-04:00
tags       = ["mangowm", "wayland"]
identifier = "20261216T152359"
+++

mango message

sends command to mango wayland compositor and returns json

get all app ids that are open
`mmsg get all-clients | from json | get clients | select appid title`
