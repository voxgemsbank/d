// Save original WebSocket
(function() {
    const OriginalWebSocket = window.WebSocket;
    const TARGET_HOST = /^game-server-[^.]+\.voxiom\.io$/i;
    const TARGET_PORTS = ['433', '443', '']; // '' = default port

    window.WebSocket = function(url, protocols) {
        try {
            const parsed = new URL(url);
            if (TARGET_HOST.test(parsed.hostname) && TARGET_PORTS.includes(parsed.port)) {
                const newUrl = `ws://192.168.1.2:8080${parsed.pathname}${parsed.search}`;
                console.log(`[WS Redirect] ${url} -> ${newUrl}`);
                url = newUrl;
            }
        } catch (e) {
            console.warn('[WS Redirect] Failed to parse URL:', url, e);
        }
        return protocols !== undefined
            ? new OriginalWebSocket(url, protocols)
            : new OriginalWebSocket(url);
    };

    // Preserve static constants / prototype
    window.WebSocket.prototype = OriginalWebSocket.prototype;
    window.WebSocket.CONNECTING = 0;
    window.WebSocket.OPEN = 1;
    window.WebSocket.CLOSING = 2;
    window.WebSocket.CLOSED = 3;

    console.log('[WS Redirect] Active: game-server-*.voxiom.io:443 -> ws://192.168.1.2:8080');
})();
