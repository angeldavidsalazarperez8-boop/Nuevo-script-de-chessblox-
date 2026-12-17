--[[
GOAT GEMINIS ASSISTANT v6 - MOTOR INTEGRADO + UI + FLECHAS 2D (SIN 3D)
Compatible con Roblox Luau / Delta Executor
]]

if not game:IsLoaded() then
	game.Loaded:Wait()
end

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
while not player do
	task.wait()
	player = Players.LocalPlayer
end

local playerGui = player:WaitForChild("PlayerGui")

if _G.GoatGeminisCleanup then
	pcall(_G.GoatGeminisCleanup)
end

local connections = {}
local createdInstances = {}
local active = true

local function trackConn(conn)
	connections[#connections + 1] = conn
	return conn
end

local function trackInst(inst)
	createdInstances[#createdInstances + 1] = inst
	return inst
end

-- ============================================================================
-- 1. MOTOR INTEGRADO (GOAT GEMINIS ENGINE 64)
-- ============================================================================
local Engine = {}
do
	local abs, floor, max, min = math.abs, math.floor, math.max, math.min
	local INF, MATE, MAX_PLY = 10000000, 900000, 64

	local VALUE = {[1] = 100, [2] = 320, [3] = 335, [4] = 500, [5] = 950, [6] = 20000}
	local KNIGHT = {{1,2},{2,1},{2,-1},{1,-2},{-1,-2},{-2,-1},{-2,1},{-1,2}}
	local BISHOP = {{1,1},{1,-1},{-1,1},{-1,-1}}
	local ROOK = {{1,0},{-1,0},{0,1},{0,-1}}
	local KING = {{1,0},{-1,0},{0,1},{0,-1},{1,1},{1,-1},{-1,1},{-1,-1}}

	local function fileOf(s) return (s - 1) % 8 end
	local function rankOf(s) return floor((s - 1) / 8) end
	local function square(f, r) return r * 8 + f + 1 end
	local function valid(f, r) return f >= 0 and f < 8 and r >= 0 and r < 8 end
	local function sign(n) return n > 0 and 1 or (n < 0 and -1 or 0) end

	local function cloneBoard(b)
		local out = {}
		for i = 1, 64 do out[i] = b[i] or 0 end
		return out
	end

	local function xorFallback(a, b)
		local result, bit = 0, 1
		a, b = a % 4294967296, b % 4294967296
		for _ = 1, 32 do
			if a % 2 ~= b % 2 then result = result + bit end
			a, b = floor(a / 2), floor(b / 2)
			bit = bit * 2
		end
		return result
	end

	local bxor = (bit32 and bit32.bxor) or xorFallback
	local seed = 823741
	local function random32()
		seed = (seed * 16807) % 2147483647
		return seed % 4294967296
	end

	local ZPIECE, ZCASTLE, ZEP = {}, {}, {}
	for p = 1, 12 do
		ZPIECE[p] = {}
		for s = 1, 64 do ZPIECE[p][s] = random32() end
	end
	for i = 0, 15 do ZCASTLE[i] = random32() end
	for i = 0, 7 do ZEP[i] = random32() end
	local ZTURN = random32()

	local function pieceHashIndex(p) return p > 0 and p or 6 + abs(p) end

	local function calculateHash(pos)
		local h = 0
		for s = 1, 64 do
			local p = pos.board[s]
			if p ~= 0 then h = bxor(h, ZPIECE[pieceHashIndex(p)][s]) end
		end
		local castleIdx = max(0, min(15, floor(pos.castling or 0)))
		h = bxor(h, ZCASTLE[castleIdx])
		if pos.ep then h = bxor(h, ZEP[fileOf(pos.ep)]) end
		if pos.turn == -1 then h = bxor(h, ZTURN) end
		return h
	end

	local function recordRepetition(pos, delta)
		if not pos.repetitions then pos.repetitions = {} end
		local h = pos.hash
		pos.repetitions[h] = (pos.repetitions[h] or 0) + delta
		if pos.repetitions[h] <= 0 then pos.repetitions[h] = nil end
	end

	local function newPosition()
		local b = {}
		for i = 1, 64 do b[i] = 0 end
		local back = {4, 2, 3, 5, 6, 3, 2, 4}
		for f = 0, 7 do
			b[square(f, 0)] = back[f + 1]
			b[square(f, 1)] = 1
			b[square(f, 6)] = -1
			b[square(f, 7)] = -back[f + 1]
		end
		local p = {
			board = b, turn = 1, castling = 15, ep = nil,
			halfmove = 0, fullmove = 1, king = {5, 61},
			history = {}, repetitions = {}
		}
		p.hash = calculateHash(p)
		recordRepetition(p, 1)
		return p
	end
	Engine.newPosition = newPosition

	function Engine.setPosition(pos, board, turn)
		pos.board = cloneBoard(board)
		pos.turn = turn or 1
		pos.castling = 0
		pos.ep = nil
		pos.halfmove = 0
		pos.fullmove = 1
		pos.history = {}
		pos.repetitions = {}
		for s = 1, 64 do
			if pos.board[s] == 6 then pos.king[1] = s
			elseif pos.board[s] == -6 then pos.king[2] = s end
		end
		pos.hash = calculateHash(pos)
		recordRepetition(pos, 1)
		return pos
	end

	function Engine.fromFEN(fen)
		local fields = {}
		for token in string.gmatch(fen or "", "%S+") do fields[#fields + 1] = token end
		local pos = newPosition()
		local board = {}
		for i = 1, 64 do board[i] = 0 end
		local rows = {}
		for row in string.gmatch(fields[1] or "8/8/8/8/8/8/8/8", "[^/]+") do
			rows[#rows + 1] = row
		end
		local chars = {P = 1, N = 2, B = 3, R = 4, Q = 5, K = 6}
		for r = 0, 7 do
			local f = 0
			local row = rows[8 - r] or ""
			for i = 1, #row do
				local c = string.sub(row, i, i)
				local n = tonumber(c)
				if n then
					f = f + n
				else
					local p = chars[string.upper(c)]
					if p and f < 8 then
						if c == string.lower(c) then p = -p end
						board[square(f, r)] = p
						f = f + 1
					end
				end
			end
		end
		pos.board = board
		pos.turn = fields[2] == "b" and -1 or 1
		local rights = fields[3] or "-"
		pos.castling = 0
		if string.find(rights, "K", 1, true) then pos.castling = pos.castling + 1 end
		if string.find(rights, "Q", 1, true) then pos.castling = pos.castling + 2 end
		if string.find(rights, "k", 1, true) then pos.castling = pos.castling + 4 end
		if string.find(rights, "q", 1, true) then pos.castling = pos.castling + 8 end
		pos.ep = nil
		if fields[4] and fields[4] ~= "-" then
			local f = string.byte(fields[4], 1) - 97
			local r = tonumber(string.sub(fields[4], 2, 2)) - 1
			if valid(f, r) then pos.ep = square(f, r) end
		end
		pos.halfmove = tonumber(fields[5]) or 0
		pos.fullmove = tonumber(fields[6]) or 1
		pos.king = {5, 61}
		for s = 1, 64 do
			if board[s] == 6 then pos.king[1] = s
			elseif board[s] == -6 then pos.king[2] = s end
		end
		pos.history = {}
		pos.repetitions = {}
		pos.hash = calculateHash(pos)
		recordRepetition(pos, 1)
		return pos
	end

	local function isAttacked(pos, target, bySide)
		local b = pos.board
		local tf, tr = fileOf(target), rankOf(target)
		local pr = tr - bySide
		for _, df in ipairs({-1, 1}) do
			local f = tf - df
			if valid(f, pr) and b[square(f, pr)] == bySide then return true end
		end
		for _, d in ipairs(KNIGHT) do
			local f, r = tf + d[1], tr + d[2]
			if valid(f, r) and b[square(f, r)] == bySide * 2 then return true end
		end
		for _, d in ipairs(KING) do
			local f, r = tf + d[1], tr + d[2]
			if valid(f, r) and b[square(f, r)] == bySide * 6 then return true end
		end
		for _, d in ipairs(BISHOP) do
			local f, r = tf + d[1], tr + d[2]
			while valid(f, r) do
				local p = b[square(f, r)]
				if p ~= 0 then
					if sign(p) == bySide and (abs(p) == 3 or abs(p) == 5) then return true end
					break
				end
				f, r = f + d[1], r + d[2]
			end
		end
		for _, d in ipairs(ROOK) do
			local f, r = tf + d[1], tr + d[2]
			while valid(f, r) do
				local p = b[square(f, r)]
				if p ~= 0 then
					if sign(p) == bySide and (abs(p) == 4 or abs(p) == 5) then return true end
					break
				end
				f, r = f + d[1], r + d[2]
			end
		end
		return false
	end

	function Engine.isInCheck(pos, side)
		side = side or pos.turn
		return isAttacked(pos, pos.king[side == 1 and 1 or 2], -side)
	end

	local function addMove(list, from, to, promo, flags)
		list[#list + 1] = {from = from, to = to, promo = promo or 0, flags = flags or 0}
	end

	local function generatePseudo(pos, capturesOnly)
		local moves, b, side = {}, pos.board, pos.turn
		for from = 1, 64 do
			local p = b[from]
			if p ~= 0 and sign(p) == side then
				local t, f, r = abs(p), fileOf(from), rankOf(from)
				if t == 1 then
					local dir = side
					local startRank = side == 1 and 1 or 6
					local promoRank = side == 1 and 7 or 0
					if not capturesOnly then
						local nr = r + dir
						if valid(f, nr) then
							local to = square(f, nr)
							if b[to] == 0 then
								if nr == promoRank then
									for _, pt in ipairs({5, 4, 3, 2}) do addMove(moves, from, to, pt) end
								else
									addMove(moves, from, to)
									if r == startRank then
										local to2 = square(f, r + 2 * dir)
										if b[to2] == 0 then addMove(moves, from, to2, nil, 8) end
									end
								end
							end
						end
					end
					for _, df in ipairs({-1, 1}) do
						local nf, nr = f + df, r + dir
						if valid(nf, nr) then
							local to = square(nf, nr)
							if (b[to] ~= 0 and sign(b[to]) == -side) or to == pos.ep then
								if nr == promoRank then
									for _, pt in ipairs({5, 4, 3, 2}) do addMove(moves, from, to, pt, 1) end
								else
									addMove(moves, from, to, nil, 1)
								end
							end
						end
					end
				elseif t == 2 then
					for _, d in ipairs(KNIGHT) do
						local nf, nr = f + d[1], r + d[2]
						if valid(nf, nr) then
							local to = square(nf, nr)
							if b[to] == 0 then
								if not capturesOnly then addMove(moves, from, to) end
							elseif sign(b[to]) == -side then
								addMove(moves, from, to, nil, 1)
							end
						end
					end
				elseif t == 3 or t == 4 or t == 5 then
					local dirs = {}
					if t == 3 or t == 5 then
						for _, d in ipairs(BISHOP) do dirs[#dirs + 1] = d end
					end
					if t == 4 or t == 5 then
						for _, d in ipairs(ROOK) do dirs[#dirs + 1] = d end
					end
					for _, d in ipairs(dirs) do
						local nf, nr = f + d[1], r + d[2]
						while valid(nf, nr) do
							local to = square(nf, nr)
							if b[to] == 0 then
								if not capturesOnly then addMove(moves, from, to) end
							else
								if sign(b[to]) == -side then addMove(moves, from, to, nil, 1) end
								break
							end
							nf, nr = nf + d[1], nr + d[2]
						end
					end
				elseif t == 6 then
					for _, d in ipairs(KING) do
						local nf, nr = f + d[1], r + d[2]
						if valid(nf, nr) then
							local to = square(nf, nr)
							if b[to] == 0 then
								if not capturesOnly then addMove(moves, from, to) end
							elseif sign(b[to]) == -side then
								addMove(moves, from, to, nil, 1)
							end
						end
					end
					if not capturesOnly then
						if side == 1 and from == 5 then
							if pos.castling % 4 >= 1 and b[6] == 0 and b[7] == 0 and b[8] == 4
								and not isAttacked(pos, 5, -1) and not isAttacked(pos, 6, -1)
								and not isAttacked(pos, 7, -1) then addMove(moves, 5, 7, nil, 2) end
							if pos.castling % 4 >= 2 and b[4] == 0 and b[3] == 0 and b[2] == 0 and b[1] == 4
								and not isAttacked(pos, 5, -1) and not isAttacked(pos, 4, -1)
								and not isAttacked(pos, 3, -1) then addMove(moves, 5, 3, nil, 2) end
						elseif side == -1 and from == 61 then
							if floor(pos.castling / 4) % 2 == 1 and b[62] == 0 and b[63] == 0 and b[64] == -4
								and not isAttacked(pos, 61, 1) and not isAttacked(pos, 62, 1)
								and not isAttacked(pos, 63, 1) then addMove(moves, 61, 63, nil, 2) end
							if floor(pos.castling / 8) % 2 == 1 and b[60] == 0 and b[59] == 0 and b[58] == 0 and b[57] == -4
								and not isAttacked(pos, 61, 1) and not isAttacked(pos, 60, 1)
								and not isAttacked(pos, 59, 1) then addMove(moves, 61, 59, nil, 2) end
						end
					end
				end
			end
		end
		return moves
	end

	local function makeMove(pos, m)
		local b, from, to, side = pos.board, m.from, m.to, pos.turn
		local moving, captured = b[from], b[to]
		local u = {
			captured = captured, ep = pos.ep, castling = pos.castling,
			halfmove = pos.halfmove, fullmove = pos.fullmove,
			king1 = pos.king[1], king2 = pos.king[2],
			hash = pos.hash, capturedSquare = to
		}
		if abs(moving) == 1 and to == pos.ep and captured == 0 then
			u.capturedSquare = to - side * 8
			u.captured = b[u.capturedSquare]
			b[u.capturedSquare] = 0
		end
		b[from] = 0
		b[to] = (m.promo and m.promo ~= 0) and side * m.promo or moving
		if m.flags == 2 then
			if to == 7 then b[8], b[6] = 0, 4
			elseif to == 3 then b[1], b[4] = 0, 4
			elseif to == 63 then b[64], b[62] = 0, -4
			elseif to == 59 then b[57], b[60] = 0, -4 end
		end
		if abs(moving) == 6 then pos.king[side == 1 and 1 or 2] = to end
		if from == 5 or to == 5 then pos.castling = pos.castling - pos.castling % 4 end
		if from == 61 or to == 61 then pos.castling = pos.castling - floor(pos.castling / 4) * 4 end
		if from == 1 or to == 1 then if floor(pos.castling / 2) % 2 == 1 then pos.castling = pos.castling - 2 end end
		if from == 8 or to == 8 then if pos.castling % 2 == 1 then pos.castling = pos.castling - 1 end end
		if from == 57 or to == 57 then if floor(pos.castling / 8) % 2 == 1 then pos.castling = pos.castling - 8 end end
		if from == 64 or to == 64 then if floor(pos.castling / 4) % 2 == 1 then pos.castling = pos.castling - 4 end end
		pos.ep = nil
		if abs(moving) == 1 and abs(to - from) == 16 then pos.ep = (from + to) / 2 end
		if abs(moving) == 1 or captured ~= 0 then pos.halfmove = 0 else pos.halfmove = pos.halfmove + 1 end
		if side == -1 then pos.fullmove = pos.fullmove + 1 end
		pos.turn = -side
		pos.hash = calculateHash(pos)
		recordRepetition(pos, 1)
		return u
	end

	local function undoMove(pos, m, u)
		recordRepetition(pos, -1)
		local b, from, to = pos.board, m.from, m.to
		pos.turn = -pos.turn
		local side = pos.turn
		local moved = b[to]
		b[from] = (m.promo and m.promo ~= 0) and side or moved
		b[to] = 0
		b[u.capturedSquare] = u.captured
		if m.flags == 2 then
			if to == 7 then b[8], b[6] = 4, 0
			elseif to == 3 then b[1], b[4] = 4, 0
			elseif to == 63 then b[64], b[62] = -4, 0
			elseif to == 59 then b[57], b[60] = -4, 0 end
		end
		pos.ep, pos.castling = u.ep, u.castling
		pos.halfmove, pos.fullmove = u.halfmove, u.fullmove
		pos.king[1], pos.king[2] = u.king1, u.king2
		pos.hash = u.hash
	end
	Engine.makeMove = makeMove
	Engine.undoMove = undoMove

	local function generateLegal(pos)
		local pseudo, legal = generatePseudo(pos, false), {}
		local side = pos.turn
		for i = 1, #pseudo do
			local m = pseudo[i]
			local u = makeMove(pos, m)
			local illegal = isAttacked(pos, pos.king[side == 1 and 1 or 2], pos.turn)
			undoMove(pos, m, u)
			if not illegal then legal[#legal + 1] = m end
		end
		return legal
	end
	function Engine.generateLegalMoves(pos) return generateLegal(pos) end

	local function centerBonus(f, r)
		return (min(f, 7 - f) + min(r, 7 - r)) * 3
	end

	local function kingSafetyScore(pos, kingSquare, side)
		if not kingSquare then return 0 end
		local b = pos.board
		local kf, kr = fileOf(kingSquare), rankOf(kingSquare)
		local shield = 0
		local frontRank = kr + side
		if frontRank >= 0 and frontRank <= 7 then
			for df = -1, 1 do
				local f = kf + df
				if valid(f, frontRank) and b[square(f, frontRank)] == side then
					shield = shield + 12
				end
			end
		end
		local danger = 0
		for _, d in ipairs(KING) do
			local f, r = kf + d[1], kr + d[2]
			if valid(f, r) then
				local p = b[square(f, r)]
				if p ~= 0 and sign(p) == -side then danger = danger + 10 end
			end
		end
		return shield - danger
	end

	local function evaluate(pos)
		local b, score, phase = pos.board, 0, 0
		local material = {0, 0}
		for s = 1, 64 do
			local p = b[s]
			if p ~= 0 then
				local side, t = sign(p), abs(p)
				local f, r = fileOf(s), rankOf(s)
				material[side == 1 and 1 or 2] = material[side == 1 and 1 or 2] + VALUE[t]
				if t == 2 or t == 3 then phase = phase + 1
				elseif t == 4 then phase = phase + 2
				elseif t == 5 then phase = phase + 4 end
				local positional = 0
				if t == 1 then
					local advance = side == 1 and r or (7 - r)
					positional = advance * advance * 2
					if f >= 2 and f <= 5 then positional = positional + 8 end
					local passed = true
					for ff = max(0, f - 1), min(7, f + 1) do
						local rr = r + side
						while rr >= 0 and rr <= 7 do
							if b[square(ff, rr)] == -side then passed = false; break end
							rr = rr + side
						end
					end
					if passed then positional = positional + advance * advance * 4 end
				elseif t == 2 or t == 3 then
					positional = centerBonus(f, r)
				elseif t == 4 then
					local advance = side == 1 and r or (7 - r)
					if advance == 6 then positional = 18 end
				elseif t == 5 then
					positional = centerBonus(f, r) * 2
				elseif t == 6 then
					if phase <= 8 then positional = centerBonus(f, r) * 4
					else positional = -min(min(f, 7 - f), min(r, 7 - r)) * 8 end
				end
				score = score + side * positional
			end
		end
		score = score + material[1] - material[2]
		if phase > 6 then
			score = score + kingSafetyScore(pos, pos.king[1], 1) - kingSafetyScore(pos, pos.king[2], -1)
		end
		local wb, bb = 0, 0
		for s = 1, 64 do
			if b[s] == 3 then wb = wb + 1 elseif b[s] == -3 then bb = bb + 1 end
		end
		if wb >= 2 then score = score + 35 end
		if bb >= 2 then score = score - 35 end
		return score * pos.turn
	end
	Engine.evaluate = evaluate

	local TT = {}
	local EXACT, LOWER, UPPER = 0, 1, 2
	local killers, history = {}, {}
	for ply = 1, MAX_PLY do killers[ply] = {nil, nil} end
	for s = 1, 64 do
		history[s] = {}
		for t = 1, 64 do history[s][t] = 0 end
	end

	local nodes, stopped, nodeLimit, deadlineClock = 0, false, 0, nil
	local function timeExceeded()
		if not active or stopped then stopped = true; return true end
		if nodeLimit > 0 and nodes >= nodeLimit then stopped = true; return true end
		if deadlineClock and (nodes % 512 == 0) and os.clock() >= deadlineClock then stopped = true; return true end
		return false
	end

	local function isCapture(pos, m)
		return pos.board[m.to] ~= 0 or (abs(pos.board[m.from]) == 1 and m.to == pos.ep)
	end

	local function moveScore(pos, m, ttMove, ply)
		if ttMove and m.from == ttMove.from and m.to == ttMove.to and m.promo == ttMove.promo then return 20000000 end
		local target = pos.board[m.to]
		local attacker = abs(pos.board[m.from])
		if isCapture(pos, m) then
			return 1000000 + (target ~= 0 and VALUE[abs(target)] or 100) * 10 - VALUE[attacker]
		end
		if m.promo and m.promo ~= 0 then return 900000 + VALUE[m.promo] end
		local k = killers[ply]
		if k then
			if k[1] and k[1].from == m.from and k[1].to == m.to then return 800000 end
			if k[2] and k[2].from == m.from and k[2].to == m.to then return 700000 end
		end
		return history[m.from][m.to]
	end

	local function orderMoves(pos, moves, ttMove, ply)
		for i = 1, #moves do moves[i].order = moveScore(pos, moves[i], ttMove, ply) end
		table.sort(moves, function(a, b) return a.order > b.order end)
	end

	local function rememberKiller(m, ply)
		local k = killers[ply]
		if k and (not k[1] or k[1].from ~= m.from or k[1].to ~= m.to) then
			k[2] = k[1]; k[1] = {from = m.from, to = m.to}
		end
	end

	local function quiescence(pos, alpha, beta, ply, qdepth)
		nodes = nodes + 1
		if timeExceeded() then return evaluate(pos) end
		if ply >= MAX_PLY - 1 or qdepth <= 0 then return evaluate(pos) end
		local inCheck = Engine.isInCheck(pos)
		local stand = evaluate(pos)
		if not inCheck then
			if stand >= beta then return beta end
			if stand > alpha then alpha = stand end
		end
		local moves = generatePseudo(pos, not inCheck)
		orderMoves(pos, moves, nil, ply + 1)
		local legalCount = 0
		for i = 1, #moves do
			local m = moves[i]
			local u = makeMove(pos, m)
			local legal = not isAttacked(pos, pos.king[pos.turn == 1 and 2 or 1], pos.turn)
			if legal then
				legalCount = legalCount + 1
				local score = -quiescence(pos, -beta, -alpha, ply + 1, qdepth - 1)
				undoMove(pos, m, u)
				if stopped then return alpha end
				if score >= beta then return beta end
				if score > alpha then alpha = score end
			else
				undoMove(pos, m, u)
			end
		end
		if inCheck and legalCount == 0 then return -MATE + ply end
		return alpha
	end

	local function search(pos, depth, alpha, beta, ply, allowNull)
		nodes = nodes + 1
		if timeExceeded() then return evaluate(pos) end
		if ply >= MAX_PLY - 1 then return evaluate(pos) end
		if pos.halfmove >= 100 then return 0 end
		if ply > 0 and pos.repetitions and (pos.repetitions[pos.hash] or 0) >= 2 then return 0 end
		local hash = pos.hash
		local originalAlpha = alpha
		local inCheck = Engine.isInCheck(pos)
		if inCheck then depth = depth + 1 end
		if depth <= 0 then return quiescence(pos, alpha, beta, ply, 12) end
		local entry = TT[hash]
		local ttMove = entry and entry.move
		if entry and entry.depth >= depth and ply > 0 then
			local score = entry.score
			if score > MATE - 1000 then score = score - ply
			elseif score < -MATE + 1000 then score = score + ply end
			if entry.flag == EXACT then return score
			elseif entry.flag == LOWER and score >= beta then return score
			elseif entry.flag == UPPER and score <= alpha then return score end
		end
		if allowNull and not inCheck and depth >= 3 and ply > 0 and abs(evaluate(pos)) > 150 then
			local oldTurn, oldEP, oldHash = pos.turn, pos.ep, pos.hash
			pos.turn = -pos.turn; pos.ep = nil; pos.hash = calculateHash(pos)
			local reduction = depth >= 6 and 3 or 2
			local score = -search(pos, depth - 1 - reduction, -beta, -beta + 1, ply + 1, false)
			pos.turn, pos.ep, pos.hash = oldTurn, oldEP, oldHash
			if stopped then return score end
			if score >= beta then return beta end
		end
		local moves = generatePseudo(pos, false)
		orderMoves(pos, moves, ttMove, ply + 1)
		local legalCount, bestScore, bestMove = 0, -INF, nil
		for i = 1, #moves do
			local m = moves[i]
			local capture = isCapture(pos, m)
			local u = makeMove(pos, m)
			local legal = not isAttacked(pos, pos.king[pos.turn == 1 and 2 or 1], pos.turn)
			if legal then
				legalCount = legalCount + 1
				local score
				if legalCount == 1 then
					score = -search(pos, depth - 1, -beta, -alpha, ply + 1, true)
				else
					local reduction = 0
					if depth >= 3 and legalCount >= 4 and not capture and not inCheck and not m.promo then
						reduction = 1
						if depth >= 6 and legalCount >= 8 then reduction = 2 end
					end
					score = -search(pos, depth - 1 - reduction, -alpha - 1, -alpha, ply + 1, true)
					if score > alpha and score < beta then
						score = -search(pos, depth - 1, -beta, -alpha, ply + 1, true)
					end
				end
				undoMove(pos, m, u)
				if stopped then return score end
				if score > bestScore then bestScore, bestMove = score, m end
				if score > alpha then alpha = score end
				if alpha >= beta then
					if not capture then
						rememberKiller(m, ply + 1)
						history[m.from][m.to] = min(100000, history[m.from][m.to] + depth * depth)
					end
					break
				end
			else
				undoMove(pos, m, u)
			end
		end
		if legalCount == 0 then return inCheck and (-MATE + ply) or 0 end
		local flag = EXACT
		if bestScore <= originalAlpha then flag = UPPER
		elseif bestScore >= beta then flag = LOWER end
		if not stopped then
			local stored = bestScore
			if stored > MATE - 1000 then stored = stored + ply
			elseif stored < -MATE + 1000 then stored = stored - ply end
			TT[hash] = {depth = depth, score = stored, flag = flag, move = bestMove}
		end
		return bestScore
	end

	local function moveToString(m)
		if not m then return nil end
		local function name(s) return string.char(97 + fileOf(s)) .. tostring(rankOf(s) + 1) end
		local result = name(m.from) .. name(m.to)
		if m.promo and m.promo ~= 0 then
			local chars = {[2] = "n", [3] = "b", [4] = "r", [5] = "q"}
			result = result .. (chars[m.promo] or "q")
		end
		return result
	end
	Engine.moveToString = moveToString

	local function searchRoot(pos, depth, alpha, beta)
		local moves = generateLegal(pos)
		if #moves == 0 then
			if Engine.isInCheck(pos) then return nil, -MATE end
			return nil, 0
		end
		local entry = TT[pos.hash]
		orderMoves(pos, moves, entry and entry.move, 1)
		local bestMove, bestScore = nil, -INF
		for i = 1, #moves do
			local m = moves[i]
			local u = makeMove(pos, m)
			local score
			if i == 1 then
				score = -search(pos, depth - 1, -beta, -alpha, 1, true)
			else
				score = -search(pos, depth - 1, -alpha - 1, -alpha, 1, true)
				if score > alpha and score < beta then
					score = -search(pos, depth - 1, -beta, -alpha, 1, true)
				end
			end
			undoMove(pos, m, u)
			if stopped then break end
			if score > bestScore then bestScore, bestMove = score, m end
			if score > alpha then alpha = score end
			if alpha >= beta then break end
		end
		return bestMove, bestScore
	end

	function Engine.search(pos, options)
		options = options or {}
		local maxDepth = max(1, min(options.depth or 12, MAX_PLY - 2))
		local timeLimit = options.time or 1200
		nodeLimit = options.nodes or 0
		nodes, stopped = 0, false
		local startTime = os.clock()
		deadlineClock = (timeLimit and timeLimit > 0) and (startTime + (timeLimit / 1000)) or nil
		local bestMove, bestScore, completedDepth = nil, 0, 0
		for depth = 1, maxDepth do
			if timeExceeded() then break end
			local alpha, beta = -INF, INF
			if depth >= 4 and completedDepth > 0 then alpha, beta = bestScore - 40, bestScore + 40 end
			local move, score = searchRoot(pos, depth, alpha, beta)
			if not stopped and (score <= alpha or score >= beta) then
				move, score = searchRoot(pos, depth, -INF, INF)
			end
			if stopped then break end
			if move then bestMove, bestScore, completedDepth = move, score, depth else break end
			local elapsed = (os.clock() - startTime) * 1000
			if options.onDepth then
				options.onDepth({
					depth = depth, score = score, nodes = nodes, time = elapsed,
					bestMove = move, bestMoveUCI = moveToString(move)
				})
			end
			if elapsed >= timeLimit or abs(score) > MATE - 1000 then break end
		end
		deadlineClock = nil
		return {
			move = bestMove,
			from = bestMove and bestMove.from or nil,
			to = bestMove and bestMove.to or nil,
			promotion = bestMove and bestMove.promo or nil,
			score = bestScore,
			depth = completedDepth,
			nodes = nodes,
			time = (os.clock() - startTime) * 1000,
			bestMove = moveToString(bestMove),
			stopped = stopped
		}
	end

	function Engine.suggestMove(pos, options)
		local res = Engine.search(pos, options)
		return {
			from = res.from, to = res.to, promotion = res.promotion,
			uci = res.bestMove, score = res.score, depth = res.depth,
			nodes = res.nodes, time = res.time
		}
	end
end

-- ============================================================================
-- 2. FLECHAS 2D (SIN 3D)
-- ============================================================================
local Visuals = {
	show2D = true,
	flipped = false,
}

local overlayGui = trackInst(Instance.new("ScreenGui"))
overlayGui.Name = "GoatArrows2DGui"
overlayGui.ResetOnSpawn = false
overlayGui.IgnoreGuiInset = true
overlayGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
overlayGui.Parent = playerGui

local arrow2DContainer = trackInst(Instance.new("Frame"))
arrow2DContainer.Name = "Arrow2DContainer"
arrow2DContainer.BackgroundTransparency = 1
arrow2DContainer.Size = UDim2.fromScale(1, 1)
arrow2DContainer.Parent = overlayGui

local arrow2DShaft = trackInst(Instance.new("Frame"))
arrow2DShaft.Name = "Shaft"
arrow2DShaft.BackgroundColor3 = Color3.fromRGB(0, 225, 135)
arrow2DShaft.BorderSizePixel = 0
arrow2DShaft.AnchorPoint = Vector2.new(0, 0.5)
arrow2DShaft.Visible = false
arrow2DShaft.ZIndex = 50
arrow2DShaft.Parent = arrow2DContainer
Instance.new("UICorner", arrow2DShaft).CornerRadius = UDim.new(1, 0)

local arrow2DHead = trackInst(Instance.new("Frame"))
arrow2DHead.Name = "Head"
arrow2DHead.BackgroundColor3 = Color3.fromRGB(255, 215, 0)
arrow2DHead.BorderSizePixel = 0
arrow2DHead.AnchorPoint = Vector2.new(0.5, 0.5)
arrow2DHead.Size = UDim2.fromOffset(18, 18)
arrow2DHead.Rotation = 45
arrow2DHead.Visible = false
arrow2DHead.ZIndex = 51
arrow2DHead.Parent = arrow2DContainer
Instance.new("UICorner", arrow2DHead).CornerRadius = UDim.new(0, 3)

local function clearArrow2D()
	arrow2DShaft.Visible = false
	arrow2DHead.Visible = false
end

local function findBoard2DFrame()
	local bestFrame = nil
	local bestScore = math.huge
	local vp = workspace.CurrentCamera and workspace.CurrentCamera.ViewportSize or Vector2.new(1280, 720)

	for _, gui in ipairs(playerGui:GetChildren()) do
		if gui ~= overlayGui and gui.Name ~= "GoatGeminisEngineUI" and gui:IsA("ScreenGui") and gui.Enabled then
			for _, desc in ipairs(gui:GetDescendants()) do
				if desc:IsA("GuiObject") and desc.Visible then
					local lname = string.lower(desc.Name)
					if string.find(lname, "board", 1, true) or string.find(lname, "grid", 1, true) then
						local w, h = desc.AbsoluteSize.X, desc.AbsoluteSize.Y
						if w >= 160 and h >= 160 then
							local aspectDiff = math.abs(w - h)
							local fullScreenPenalty = (w > vp.X * 0.85) and 500 or 0
							local score = aspectDiff + fullScreenPenalty
							if score < bestScore then
								bestScore = score
								bestFrame = desc
							end
						end
					end
				end
			end
		end
	end

	return bestFrame
end

local function squareToGridCoords(sq, flipped)
	local f = (sq - 1) % 8
	local r = math.floor((sq - 1) / 8)
	local gx = flipped and (7 - f) or f
	local gy = flipped and r or (7 - r)
	return gx, gy
end

local function update2DArrow(fromSq, toSq)
	if not Visuals.show2D or not fromSq or not toSq then
		clearArrow2D()
		return
	end

	local boardFrame = findBoard2DFrame()
	if not boardFrame then
		clearArrow2D()
		return
	end

	local pos0 = boardFrame.AbsolutePosition
	local size = boardFrame.AbsoluteSize
	local cellW = size.X / 8
	local cellH = size.Y / 8

	local fx, fy = squareToGridCoords(fromSq, Visuals.flipped)
	local tx, ty = squareToGridCoords(toSq, Visuals.flipped)

	local p1 = Vector2.new(pos0.X + (fx + 0.5) * cellW, pos0.Y + (fy + 0.5) * cellH)
	local p2 = Vector2.new(pos0.X + (tx + 0.5) * cellW, pos0.Y + (ty + 0.5) * cellH)
	local delta = p2 - p1
	local dist = delta.Magnitude
	if dist < 2 then
		clearArrow2D()
		return
	end

	local angleDeg = math.deg(math.atan2(delta.Y, delta.X))
	local cellMin = math.min(cellW, cellH)
	local thickness = math.clamp(cellMin * 0.14, 4, 12)
	local headSize = math.clamp(cellMin * 0.34, 14, 28)

	arrow2DShaft.Position = UDim2.fromOffset(p1.X, p1.Y)
	arrow2DShaft.Size = UDim2.fromOffset(dist, thickness)
	arrow2DShaft.Rotation = angleDeg
	arrow2DShaft.Visible = true

	arrow2DHead.Position = UDim2.fromOffset(p2.X, p2.Y)
	arrow2DHead.Size = UDim2.fromOffset(headSize, headSize)
	arrow2DHead.Rotation = angleDeg + 45
	arrow2DHead.Visible = true
end

-- ============================================================================
-- 3. INTERFAZ ARRASTRABLE Y MINIMIZABLE (UI)
-- ============================================================================
local uiGui = trackInst(Instance.new("ScreenGui"))
uiGui.Name = "GoatGeminisEngineUI"
uiGui.ResetOnSpawn = false
uiGui.Parent = playerGui

local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainPanel"
mainFrame.Size = UDim2.fromOffset(265, 200)
mainFrame.Position = UDim2.fromOffset(24, 90)
mainFrame.BackgroundColor3 = Color3.fromRGB(22, 24, 30)
mainFrame.BorderSizePixel = 0
mainFrame.Active = true
mainFrame.Parent = uiGui
Instance.new("UICorner", mainFrame).CornerRadius = UDim.new(0, 10)

local topBar = Instance.new("Frame")
topBar.Name = "TopBar"
topBar.Size = UDim2.new(1, 0, 0, 34)
topBar.BackgroundColor3 = Color3.fromRGB(34, 38, 48)
topBar.BorderSizePixel = 0
topBar.Parent = mainFrame
Instance.new("UICorner", topBar).CornerRadius = UDim.new(0, 10)

local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(1, -44, 1, 0)
titleLabel.Position = UDim2.fromOffset(10, 0)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "GOAT ENGINE 64 (2D)"
titleLabel.TextColor3 = Color3.fromRGB(240, 244, 255)
titleLabel.Font = Enum.Font.GothamBold
titleLabel.TextSize = 13
titleLabel.TextXAlignment = Enum.TextXAlignment.Left
titleLabel.Parent = topBar

local minBtn = Instance.new("TextButton")
minBtn.Size = UDim2.fromOffset(26, 26)
minBtn.Position = UDim2.new(1, -30, 0, 4)
minBtn.BackgroundColor3 = Color3.fromRGB(50, 56, 70)
minBtn.Text = "-"
minBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
minBtn.Font = Enum.Font.GothamBold
minBtn.TextSize = 16
minBtn.Parent = topBar
Instance.new("UICorner", minBtn).CornerRadius = UDim.new(0, 6)

local bodyFrame = Instance.new("Frame")
bodyFrame.Name = "Body"
bodyFrame.Size = UDim2.new(1, -16, 1, -44)
bodyFrame.Position = UDim2.fromOffset(8, 38)
bodyFrame.BackgroundTransparency = 1
bodyFrame.Parent = mainFrame

local infoLabel = Instance.new("TextLabel")
infoLabel.Size = UDim2.new(1, 0, 0, 54)
infoLabel.BackgroundColor3 = Color3.fromRGB(16, 18, 23)
infoLabel.TextColor3 = Color3.fromRGB(140, 255, 195)
infoLabel.Font = Enum.Font.Code
infoLabel.TextSize = 12
infoLabel.TextWrapped = true
infoLabel.Text = "Listo | Esperando posición..."
infoLabel.Parent = bodyFrame
Instance.new("UICorner", infoLabel).CornerRadius = UDim.new(0, 6)

local btn2D = Instance.new("TextButton")
btn2D.Size = UDim2.new(0.48, 0, 0, 30)
btn2D.Position = UDim2.new(0, 0, 0, 64)
btn2D.Font = Enum.Font.GothamSemibold
btn2D.TextSize = 12
btn2D.TextColor3 = Color3.fromRGB(255, 255, 255)
btn2D.Parent = bodyFrame
Instance.new("UICorner", btn2D).CornerRadius = UDim.new(0, 6)

local function refresh2DBtn()
	btn2D.Text = "Flecha 2D: " .. (Visuals.show2D and "ON" or "OFF")
	btn2D.BackgroundColor3 = Visuals.show2D and Color3.fromRGB(28, 125, 85) or Color3.fromRGB(65, 68, 78)
end
refresh2DBtn()

trackConn(btn2D.MouseButton1Click:Connect(function()
	Visuals.show2D = not Visuals.show2D
	refresh2DBtn()
	if not Visuals.show2D then clearArrow2D() end
end))

local btnFlip = Instance.new("TextButton")
btnFlip.Size = UDim2.new(0.48, 0, 0, 30)
btnFlip.Position = UDim2.new(0.52, 0, 0, 64)
btnFlip.BackgroundColor3 = Color3.fromRGB(52, 62, 85)
btnFlip.Text = "Vista: Blancas"
btnFlip.TextColor3 = Color3.fromRGB(255, 255, 255)
btnFlip.Font = Enum.Font.GothamSemibold
btnFlip.TextSize = 12
btnFlip.Parent = bodyFrame
Instance.new("UICorner", btnFlip).CornerRadius = UDim.new(0, 6)

trackConn(btnFlip.MouseButton1Click:Connect(function()
	Visuals.flipped = not Visuals.flipped
	btnFlip.Text = Visuals.flipped and "Vista: Negras" or "Vista: Blancas"
end))

local btnAnalyze = Instance.new("TextButton")
btnAnalyze.Size = UDim2.new(1, 0, 0, 32)
btnAnalyze.Position = UDim2.new(0, 0, 0, 102)
btnAnalyze.BackgroundColor3 = Color3.fromRGB(70, 95, 175)
btnAnalyze.Text = "Analizar ya"
btnAnalyze.TextColor3 = Color3.fromRGB(255, 255, 255)
btnAnalyze.Font = Enum.Font.GothamBold
btnAnalyze.TextSize = 12
btnAnalyze.Parent = bodyFrame
Instance.new("UICorner", btnAnalyze).CornerRadius = UDim.new(0, 6)

local dragging, dragStart, startPos = false, nil, nil
trackConn(topBar.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		dragging = true
		dragStart = input.Position
		startPos = mainFrame.Position
	end
end))
trackConn(UserInputService.InputChanged:Connect(function(input)
	if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
		local delta = input.Position - dragStart
		mainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
	end
end))
trackConn(UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		dragging = false
	end
end))

local minimized = false
trackConn(minBtn.MouseButton1Click:Connect(function()
	minimized = not minimized
	bodyFrame.Visible = not minimized
	mainFrame.Size = minimized and UDim2.fromOffset(265, 34) or UDim2.fromOffset(265, 200)
	minBtn.Text = minimized and "+" or "-"
end))

-- ============================================================================
-- 4. SINCRONIZACIÓN Y BÚSQUEDA ASÍNCRONA
-- ============================================================================
local currentPos = Engine.newPosition()
local lastHash = nil
local isComputing = false
local activeSuggestion = nil

local function getExternalPosition()
	local ok, pos = pcall(function()
		local fenAttr = workspace:GetAttribute("ChessFEN") or player:GetAttribute("ChessFEN")
		if type(fenAttr) == "string" and #fenAttr > 10 then
			return Engine.fromFEN(fenAttr)
		end
		return nil
	end)
	return ok and pos or nil
end

local function computeBestMoveAsync()
	if not active or isComputing then return end
	isComputing = true

	local snapPos = Engine.fromFEN(
		(function()
			local rows = {}
			for r = 7, 0, -1 do
				local empty, line = 0, ""
				local chars = {[1]="P",[2]="N",[3]="B",[4]="R",[5]="Q",[6]="K"}
				for f = 0, 7 do
					local p = currentPos.board[r * 8 + f + 1]
					if p == 0 then
						empty = empty + 1
					else
						if empty > 0 then line = line .. tostring(empty); empty = 0 end
						local c = chars[math.abs(p)]
						if p < 0 then c = string.lower(c) end
						line = line .. c
					end
				end
				if empty > 0 then line = line .. tostring(empty) end
				rows[#rows + 1] = line
			end
			local turnChar = currentPos.turn == 1 and "w" or "b"
			return table.concat(rows, "/") .. " " .. turnChar .. " - - 0 1"
		end)()
	)

	task.spawn(function()
		local ok, suggestion = pcall(function()
			return Engine.suggestMove(snapPos, {depth = 8, time = 450})
		end)
		isComputing = false
		if not active then return end
		if ok and suggestion and suggestion.from and suggestion.to then
			activeSuggestion = suggestion
			infoLabel.Text = string.format(
				"Mejor: %s | Eval: %d | Prof: %d\nNodos: %d (%.0f ms)",
				tostring(suggestion.uci or "?"),
				math.floor(suggestion.score or 0),
				suggestion.depth or 0,
				suggestion.nodes or 0,
				suggestion.time or 0
			)
		else
			clearArrow2D()
			infoLabel.Text = "Sin jugada sugerida o fin de partida"
		end
	end)
end

trackConn(btnAnalyze.MouseButton1Click:Connect(function()
	lastHash = nil
	computeBestMoveAsync()
end))

local accum = 0
trackConn(RunService.RenderStepped:Connect(function(dt)
	if not active then return end
	accum = accum + dt
	if accum >= 0.25 then
		accum = 0
		local extPos = getExternalPosition()
		if extPos then
			currentPos = extPos
		end
		if currentPos.hash ~= lastHash then
			lastHash = currentPos.hash
			computeBestMoveAsync()
		end
	end

	if activeSuggestion and activeSuggestion.from and activeSuggestion.to then
		update2DArrow(activeSuggestion.from, activeSuggestion.to)
	else
		clearArrow2D()
	end
end))

_G.GoatGeminisCleanup = function()
	active = false
	for _, conn in ipairs(connections) do
		pcall(function() conn:Disconnect() end)
	end
	for _, inst in ipairs(createdInstances) do
		pcall(function() inst:Destroy() end)
	end
end
